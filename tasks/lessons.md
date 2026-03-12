# Lessons Learned

## 2026-03-11

### Correction Pattern: Feature vs Foundation Classification
- User correction: architecture/system-overview and service lifecycle should not be treated as product features.
- Preventive rule:
  - Classify documents as `Foundation` when they define architecture boundaries, lifecycle orchestration, or system structure.
  - Classify as `Feature` only when there is a concrete runtime capability exposed to clients/operators.
- Enforcement step before writing plans:
  - For each doc, answer: "Does this define a user/operator-visible capability?"
  - If no, route it to `foundation-*` plan naming and foundation section in roadmap/index.
