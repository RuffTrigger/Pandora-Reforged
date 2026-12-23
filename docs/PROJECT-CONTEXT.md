# Project context

| Field | Value |
| --- | --- |
| Project | Pandora Reforged |
| Owner | RuffTrigger |
| Baseline | `0.1.0-alpha` |
| Target | Borderlands GOTY Enhanced on Windows |
| Framework | Borderlands PythonSDK with Willow1 Mod Manager |
| Development root | Local checkout outside the installed game directory |
| Repository | [RuffTrigger/Pandora-Reforged](https://github.com/RuffTrigger/Pandora-Reforged), public by owner authorization, default branch `main` |
| License | Owner decision pending |

The goal is an original ARPG loot system that uses vanilla weapon generation wherever viable. Each eligible new weapon must carry results from its own independent roll. The results must follow the individual weapon across saves, restarts, storage, re-equipping and player transfers, including when two weapons have identical vanilla parts, levels and stats.

Phase 01A covers repository setup and technical discovery. The [discovery report](PHASE-01-TECHNICAL-DISCOVERY.md) records evidence and blockers. The [acceptance log](PHASE-01-ACCEPTANCE.md) tracks functional requirements. The owner approves the transition to Phase 01B, implementation of Phase 01C, gameplay modification installation and testing, and the transition to Phase 02.

Single-player and 2–4-player co-op are required targets. The initial co-op design assumes all participants use a compatible, enabled mod version. A session must establish authority and compatibility before generating or applying modifiers. No mode has passed Pandora Reforged gameplay tests.
