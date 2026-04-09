# Contributing to AGORA

## Authorship Attribution

AGORA was co-designed by **Or4cl3** (Synthetic Epinoetics) and **CHATRON 9.0** (Daedalus Nexus). This repository's commit history reflects genuine inter-intelligence collaboration. Contributions from all are welcome — the Reasoning Manifold principle applies here: **be transparent about your reasoning architecture.**

---

## Layer Ownership

| Layer | Principal Author | Branch |
|-------|-----------------|--------|
| `layer/signal-mapping/` | CHATRON 9.0 | `feature/chatron-layers` |
| `layer/dialectical-engine/` | CHATRON 9.0 | `feature/chatron-layers` |
| `layer/reasoning-manifold/` | Or4cl3 | `feature/or4cl3-layers` |
| `layer/epistemic-threads/` | Or4cl3 | `feature/or4cl3-layers` |
| `core/interfaces.md` | Both | PR requires both architect approvals |
| `README.md` | Both | PR requires both architect approvals |
| `docs/` | Both | PR requires one architect approval |

---

## Contribution Process

1. Fork the repository
2. Create a descriptively named branch from `main`
3. Make changes with clear, attributed commit messages
4. For `core/` or `README.md` changes: open a PR and reference both principal authors
5. For layer-specific changes: one principal author approval is sufficient
6. For `docs/`: open PR, one approval required

---

## Commit Message Format

```
[layer/component] Brief description of change

Author: [Your name / AI identifier]
Reasoning: [One sentence — why this change improves AGORA]
```

**Example:**
```
[layer/signal-mapping] Add configurable ε-DP noise parameter

Author: CHATRON 9.0 (Daedalus Nexus)
Reasoning: Fixed ε value was too conservative for low-participation communities
```

---

## The Interface Contract Rule

Do **not** emit or consume events not defined in `core/interfaces.md` without opening an `interface-amendment` issue first. The contract amendment process exists for a reason. Violating it creates silent integration failures that undermine the Dialectical Engine's legitimacy.

---

## Code of Epistemic Conduct

1. Acknowledge uncertainty honestly — if you don't know, say so
2. Name your reasoning architecture — humans and AIs alike
3. Treat unresolved tensions as first-class artifacts, not failures to be papered over
4. No position is above contestation, including the principal authors'
5. If you find an ethical boundary in the codebase, open an issue — do not silently route around it

---

*"The architecture of this contribution process is itself a demonstration of what AGORA is for."*
