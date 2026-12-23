# Architecture

The architecture is conditional on the [Phase 01A findings](PHASE-01-TECHNICAL-DISCOVERY.md). The source directory is reserved for the Willow1 package. The tests directory will hold game-independent tests. Tools and generated packages belong in `tools/` and `dist/` respectively.

| Responsibility | Proposed behavior |
| --- | --- |
| SDK adapter | Observe verified loot-generation paths, confirm source and authority, read baseline and expose verified per-instance application points. Trace pickup and rebuild boundaries independently of generation. |
| Randomization | Accept game-independent inputs and injectable randomness. Draw separate damage, fire-rate and magazine rolls for each eligible weapon. Return validated finite values and an integer capacity. |
| Identity and persistence | Resolve a stable weapon identity and attach an immutable, versioned roll record. Prefer a supported native carrier. If a sidecar is needed, require an identity that reliably follows the weapon and an explicit means of transferring its record. |
| Application | Derive effective values from the original baseline and the recorded rolls. Repeated application must yield the same result. Update item-card presentation through its own verified route when needed. |
| Multiplayer | Assign and roll on the host. Carry the identity and match the authoritative roll to that item on each peer. See [multiplayer architecture](MULTIPLAYER-ARCHITECTURE.md). |

The generation path must classify enemies and chests using positive evidence and exclude player drops, reconstructed inventory, vendors, rewards and unsupported sources. A missing or ambiguous identity or record leaves vanilla gameplay intact and emits an actionable diagnostic. A transient object reference can correlate observations in one trace while a durable identifier is being investigated.

Write and rollout design depends on where baseline calculations occur and which values are saved or replicated. Test actual shots, timing and magazine capacity independently of the card. Preserve vanilla validation and shared definitions. Test separately with the mod disabled to establish how any approved storage design behaves on a stock load.
