# Multiplayer architecture

## Evidence and target

The target is 2–4-player co-op with a compatible, enabled build on every peer. The installed SDK provides a local hook and reflection API. The [discovery report](PHASE-01-TECHNICAL-DISCOVERY.md) records the current evidence about the native game paths. Authority at the generation boundary, item replication, replication of effective attributes, and any reliable custom transport require runtime verification.

## Proposed authority and transfer

1. Establish that the generating process has session authority and that all peers support the mod's current schema. Handle standalone play as an authoritative session once the same checks are verified there.
2. Observe eligible vanilla generation on the host. For each distinct weapon, bind the durable identity and immutable roll before the weapon becomes available to a client. Clients consume the host result and apply it against their verified baseline as needed.
3. Use a native carrier if it survives pickup, ownership change, storage, client save and later loading on another host. Test the carrier and the effective weapon values separately. If the game carries only an identifier, a verified mod-supported path must deliver its versioned roll record to the receiving player and make it durable for offline use.
4. Treat repeated delivery of the same identity and record as an idempotent replay. Handle conflicting records for the same identity, absent records, unsupported versions and unknown authority by skipping mod application and logging the failure. Resolve late joins and reconnections from authoritative records only after matching those records to the replicated items.

The party host may change when a client leaves and joins a new game. An acquired roll must be recoverable on that client through an item-bound carrier or an already-delivered durable record linked to the same identity. A host-local sidecar cannot meet that requirement on its own. Gameplay integration stays gated while the transfer and recovery paths remain unproven.

## Verification

Use the [multiplayer acceptance scenarios](PHASE-01-ACCEPTANCE.md#manual-multiplayer-scenarios) after the single-player prototype is stable. For each route, record which process generated the weapon, which peers received the identity and the exact roll, where damage and ammo changes are authoritative, and which state each receiving player can recover after a restart. Compare two simultaneously present weapons with identical vanilla data throughout the run.
