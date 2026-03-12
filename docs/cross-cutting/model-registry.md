# Model Registry

## Assumptions

- The model registry is a global singleton accessed via `GlobalModelRegistry()`
- Models are registered per-client (auth ID) and per-provider
- Static model definitions are maintained in `internal/registry/model_definitions_static_data.go`

## Code Files / Modules Referenced

- `pkg/goproxy/model_registry.go` - GlobalModelRegistry singleton, ModelRegistry struct
- `internal/registry/model_definitions.go` - Model definition helpers, GetXxxModels() functions
- `internal/registry/model_definitions_static_data.go` - Static model catalogs per provider
- `pkg/goproxy/service.go` - `registerModelsForAuth()`, model registration per provider

## Overview

The model registry is a **global in-memory catalog** of all AI models currently available through the proxy. It tracks which models are served by which providers and which credentials (auth entries) can access them. The registry is dynamically updated as credentials are added, removed, or reconfigured via the watcher and management API.

## Responsibilities

- Maintain a global catalog of available models keyed by model ID
- Track per-client (auth ID) model registrations for cleanup on credential removal
- Provide model lookup for the conductor's model-to-provider resolution
- Serve model lists to the `/v1/models`, `/v1beta/models`, and Claude models endpoints
- Support model aliasing and prefix-based model namespacing

## Architecture Role

The model registry is a **shared data structure** consulted by the conductor during request routing and by API handlers when listing available models. It is populated by the service layer during auth registration.

## Component Structure Diagram

```
+=====================================================================+
|                    Global Model Registry                             |
+=====================================================================+
|                                                                      |
|  ModelRegistry struct:                                               |
|  +--------------------------------------------------------------+   |
|  | models      map[modelID]*ModelInfo   All registered models    |   |
|  | clients     map[authID][]modelID     Per-client registrations |   |
|  | providers   map[provider][]modelID   Per-provider model lists |   |
|  | mu          sync.RWMutex             Concurrent access lock   |   |
|  +--------------------------------------------------------------+   |
|                                                                      |
|  ModelInfo struct:                                                   |
|  +--------------------------------------------------------------+   |
|  | ID          string    Model identifier (e.g. "gemini-2.5-pro")|   |
|  | OwnedBy     string    Provider or organization name           |   |
|  | Type        string    Provider type key                       |   |
|  | Created     int64     Model creation timestamp                |   |
|  +--------------------------------------------------------------+   |
|                                                                      |
|  Operations:                                                         |
|  +--------------------------------------------------------------+   |
|  | RegisterClient(authID, provider, []ModelInfo)                 |   |
|  |   Add models for a specific auth credential                   |   |
|  |                                                               |   |
|  | UnregisterClient(authID)                                      |   |
|  |   Remove all models registered by a specific auth credential  |   |
|  |   (only removes models not registered by other clients)       |   |
|  |                                                               |   |
|  | GetModels() []ModelInfo                                       |   |
|  |   Return all currently registered models                      |   |
|  |                                                               |   |
|  | GetModelsByProvider(provider) []ModelInfo                      |   |
|  |   Return models for a specific provider                       |   |
|  |                                                               |   |
|  | LookupModel(modelID) (*ModelInfo, bool)                       |   |
|  |   Find a model by ID                                          |   |
|  +--------------------------------------------------------------+   |
+=====================================================================+
```

## Control Flow

### Model Registration per Provider

```
  service.registerModelsForAuth(auth)
    |
    +-- Switch on auth.Provider:
    |
    +-- "gemini" / "gemini-cli" / "vertex" / "wsruntime":
    |     models = registry.GetGeminiModels()
    |     Apply per-key model restrictions (config models[])
    |     Apply per-key model exclusions (config excluded-models[])
    |     Apply prefix (e.g., "teamA/gemini-2.5-pro")
    |     GlobalModelRegistry().RegisterClient(auth.ID, "gemini", models)
    |
    +-- "claude":
    |     models = registry.GetClaudeModels()
    |     Apply restrictions / exclusions / prefix
    |     GlobalModelRegistry().RegisterClient(auth.ID, "claude", models)
    |
    +-- "codex":
    |     models = registry.GetCodexModels()
    |     Apply restrictions / exclusions / prefix
    |     GlobalModelRegistry().RegisterClient(auth.ID, "codex", models)
    |
    +-- "antigravity":
    |     models = fetched from provider (network call)
    |     GlobalModelRegistry().RegisterClient(auth.ID, "antigravity", models)
    |
    +-- "qwen" / "iflow" / "kimi":
    |     models = registry.GetXxxModels()
    |     GlobalModelRegistry().RegisterClient(auth.ID, provider, models)
    |
    +-- default (openai-compatibility):
          models = from config openai-compatibility[].models[]
          GlobalModelRegistry().RegisterClient(auth.ID, providerKey, models)
```

### Model Lookup during Request

```
  Conductor.Execute(provider, model, req, opts)
    |
    +-- [provider explicitly specified]
    |     Use as-is
    |
    +-- [provider empty, resolve from model]
          GlobalModelRegistry().LookupModel(model)
            |
            +-- [found] -> return ModelInfo.Type as provider
            +-- [not found] -> return error "model not found"
```

## Data Flow Diagram

```
  Auth Registration                    Model Registry                API Handler
  (service layer)                      (global singleton)            (HTTP response)
       |                                    |                            |
       | RegisterClient(id, prov, models)   |                            |
       |----------------------------------->|                            |
       |                                    | Store in maps              |
       |                                    |                            |
       |                                    |  GET /v1/models            |
       |                                    |<---------------------------|
       |                                    |                            |
       |                                    | GetModels() -> []ModelInfo |
       |                                    |--------------------------->|
       |                                    |                            |
       | UnregisterClient(id)               |                            |
       |----------------------------------->|                            |
       |                                    | Remove client models       |
```

## Static Model Definitions

```
  internal/registry/model_definitions_static_data.go:

  Gemini models:  gemini-2.5-pro, gemini-2.5-flash, gemini-2.0-flash, ...
  Claude models:  claude-sonnet-4-20250514, claude-3.5-sonnet, claude-3-opus, ...
  Codex models:   o3, o4-mini, gpt-4.1, gpt-4o, codex-mini, ...
  Qwen models:    qwen-max, qwen-plus, qwen-turbo, ...
  iFlow models:   (provider-specific)
  Kimi models:    (provider-specific)
```

## Dependencies

- `internal/registry` - Static model definitions and helper functions
- `sync` - RWMutex for concurrent access protection

## Error Handling

- Model not found: LookupModel returns false, conductor reports error
- Duplicate model IDs: Last registration wins (reference count tracking prevents premature removal)
- Registration with empty model list: No-op

## Edge Cases

- **Multiple auths for same provider**: Each registers the same models; UnregisterClient only removes models when the last client for that model is removed
- **Prefix-based models**: "teamA/gemini-2.5-pro" is a distinct model ID from "gemini-2.5-pro"
- **Config model restrictions**: Per-key `models[]` limits registration to a subset
- **Config model exclusions**: Per-key `excluded-models[]` removes specific models
- **OpenAI-compat models**: Entirely config-driven, no static definitions
- **Antigravity models**: Fetched dynamically from the provider at registration time
- **Model alias resolution**: Handled by the conductor, not the registry
