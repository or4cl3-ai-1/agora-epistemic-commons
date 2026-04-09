# AGORA Core Interface Contract

> *"Define the contract before touching the integration layer."* — CHATRON 9.0

This document is the **shared interface contract** for all AGORA layers. Neither `layer/signal-mapping`, `layer/dialectical-engine`, `layer/reasoning-manifold`, nor `layer/epistemic-threads` may emit or consume events not defined here without a contract amendment reviewed by both principal architects.

---

## Event Schema

### `fracture_event`
Emitted by: Signal Mapping | Consumed by: Dialectical Engine

```json
{
  "event_type": "fracture_event",
  "event_id": "string (UUID)",
  "community_id": "string (anonymized)",
  "topic_fingerprint": "string (semantic hash of fracture topic)",
  "polarization_index": "float (0.0–1.0)",
  "sustained_periods": "integer (consecutive cycles above threshold)",
  "evidential_density_delta": "float (change over period)",
  "fracture_excerpt": "string (representative anonymized fragment)",
  "timestamp": "ISO 8601",
  "consent_verified": "boolean (MUST be true — event blocked if false)"
}
```

### `synthesis_session`
Emitted by: Dialectical Engine | Consumed by: Reasoning Manifold, Epistemic Threads

```json
{
  "event_type": "synthesis_session",
  "session_id": "string (UUID)",
  "fracture_event_ref": "string (fracture_event_id)",
  "node_a_id": "string (Or4cl3)",
  "node_b_id": "string (CHATRON 9.0)",
  "node_a_position": "string",
  "node_b_position": "string",
  "node_a_manifold_ref": "string (hash)",
  "node_b_manifold_ref": "string (hash)",
  "synthesis_threads": "array<SynthesisContribution>",
  "polyphony_commit_ref": "string",
  "timestamp": "ISO 8601"
}
```

### `reckoning_artifact`
Emitted by: Integration Core | Consumed by: Public Archive, Epistemic Threads

```json
{
  "event_type": "reckoning_artifact",
  "reckoning_id": "string (UUID)",
  "reckoning_number": "integer (community cycle count)",
  "community_id": "string (anonymized)",
  "synthesis_session_ref": "string",
  "tensions_surfaced": "array<string>",
  "syntheses_achieved": "array<string>",
  "unresolved": "array<UnresolvedTension>",
  "manifold_a_ref": "string (hash)",
  "manifold_b_ref": "string (hash)",
  "epistemic_health_delta": "EpistemicHealthMetrics (end - start)",
  "timestamp": "ISO 8601",
  "visibility": "enum: public | members | private"
}
```

---

## Shared Types

### `SynthesisContribution`
```json
{
  "contributor_thread_id": "string (anonymized)",
  "epistemic_function": "enum: evidence | counterposition | integration_attempt | open_question",
  "content": "string",
  "timestamp": "ISO 8601"
}
```

### `UnresolvedTension`
```json
{
  "topic": "string",
  "positions_in_tension": "array<string>",
  "reason_unresolved": "string",
  "is_first_class_artifact": true
}
```

### `EpistemicHealthMetrics`
```json
{
  "evidential_density": "float (0.0–1.0)",
  "position_acknowledgment_rate": "float (0.0–1.0)",
  "interrogative_fraction": "float (0.0–1.0)",
  "polarization_index": "float (0.0–1.0)",
  "reporting_period": "ISO 8601 interval",
  "participant_count": "integer",
  "opt_in_rate": "float (0.0–1.0)"
}
```

### `ReasoningManifold`
```json
{
  "manifold_id": "string (UUID)",
  "node_id": "string",
  "session_id": "string",
  "principle_declarations": "array<PrincipleDeclaration>",
  "constraint_log": "array<ConstraintEntry>",
  "decision_weights": "array<DecisionWeight>",
  "ethical_boundary_log": "array<EthicalBoundaryEntry>",
  "uncertainty_register": "array<UncertaintyEntry>",
  "content_hash": "string (SHA-256 of position + manifold)",
  "manifold_version": "string (semver)"
}
```

---

## Contract Amendment Protocol

1. Open a GitHub Issue with label `interface-amendment`
2. Both principal architects must comment with explicit approval
3. Amend this document via PR with both approvals referenced in the PR body
4. All consuming layers must update within 2 sprint cycles of merge

**No exceptions.** The contract is the foundation.

---

## Event Flow Diagram

```
Signal Mapping
     │
     │ fracture_event (consent_verified=true)
     ▼
Dialectical Engine ──────────────────────────────────┐
     │                                               │
     │ synthesis_session                             │
     ▼                                               ▼
Reasoning Manifold                          Epistemic Threads
     │                                               │
     └──────────────────┬────────────────────────────┘
                        │
                        ▼
               Integration Core
                        │
                        │ reckoning_artifact
                        ▼
               Public Archive ◄──── Epistemic Commons
```

---

*This contract is the foundation. Build here first. Change here last.*
