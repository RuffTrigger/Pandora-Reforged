# Phase 01 acceptance

## Status

Phase 01A has a [technical discovery report](PHASE-01-TECHNICAL-DISCOVERY.md). Pandora Reforged has no gameplay implementation in this baseline. No automated gameplay tests or manual single-player or multiplayer tests have run. The installed third-party SDK startup evidence establishes the SDK environment only.

| Status | Meaning |
| --- | --- |
| Passed | The cited evidence satisfies the requirement. |
| Failed | A test ran and the result contradicted the requirement. |
| Blocked | A known prerequisite prevents meaningful verification. |
| Unverified | The expected behavior has yet to be demonstrated. |

## Requirements

| # | Requirement | Planned evidence | Status |
| --- | --- | --- | --- |
| 1 | Pandora Reforged loads in GOTY Enhanced | Manual single-player startup and SDK log | Blocked by gameplay approval and implementation |
| 2 | New drops receive independent rolls | Automated seeded logic and manual enemy/chest sampling | Blocked by gameplay approval and identification of a generation hook |
| 3 | Identical base weapons retain different rolls | Automated identity isolation and manual paired round trip | Blocked by durable identity |
| 4 | Weapon damage affects gameplay | Manual controlled target damage | Unverified |
| 5 | Fire rate affects gameplay | Manual shot interval measurement | Unverified |
| 6 | Magazine capacity affects gameplay | Automated integer validation and manual shots-to-empty measurement | Unverified |
| 7 | Existing weapons retain their attributes | Manual inventory baseline and comparison | Unverified |
| 8 | Player-dropped weapons retain their roll or vanilla state | Manual drop and repickup controls | Unverified |
| 9 | Rolls survive a complete restart | Manual save, shutdown, restart and comparison | Blocked by durable identity and persistence |
| 10 | Rolls survive supported inventory and storage transitions | Manual equip, storage and inventory round trips | Blocked by durable identity and persistence |
| 11 | Repeated loads neither regenerate nor multiply rolls | Automated idempotence and manual reload cycles | Blocked by durable identity and persistence |
| 12 | Persistent weapon identity is verified | Manual paired-weapon lifecycle and co-op transfer | Blocked by lack of a verified carrier |
| 13 | Save integrity is preserved | Manual disposable-save backups and round trips | Blocked by persistence design and approval |
| 14 | Shared definitions stay intact | Manual shared-definition and sibling-weapon comparison | Unverified |
| 15 | The host alone generates co-op rolls | Manual co-op logs and authority traces | Blocked by the single-player prerequisite, unproven authority and lack of an exercised test party |
| 16 | Participating peers agree on effective attributes | Manual co-op card, damage, shot timing and magazine comparison | Blocked by the single-player prerequisite and unproven replication |
| 17 | Rolls survive player transfers | Manual co-op pickup and trade round trips | Blocked by the lack of a verified ownership-transfer carrier |
| 18 | Co-op-acquired weapons retain rolls in single-player | Manual client save, exit, restart and standalone load | Blocked by the lack of a verified ownership-transfer carrier |
| 19 | Co-op generates and applies each roll once | Automated replay logic and manual repeated delivery/rejoin traces | Blocked by the single-player prerequisite and unproven synchronization |
| 20 | Technical findings and verification results are documented | Checked-in discovery findings and this evidence log | Unverified for full Phase 01, with discovery recorded and gameplay results pending |

## Automated coverage

After implementation, exercise independent rolls with a seeded RNG, intentionally identical vanilla records with distinct identities, finite-number and integer bounds, duplicate source observations, duplicate application, missing or conflicting records, authority gating and replay. Add persistence failure and recovery coverage once Phase 01C has an approved design.

## Manual single-player scenarios

Use a backed-up disposable character. Capture source, durable identity, vanilla and effective values, and any diagnostics at each boundary.

- Generate multiple weapons from enemy loot and chests. Track two with identical vanilla data and check independent rolls. Check pre-existing and player-dropped weapons as controls.
- Measure gameplay damage, time between shots and shots per magazine. Compare those results with card values, and check another weapon sharing the same definitions.
- Save and reload repeatedly, restart the game, change maps, equip and unequip, drop and pick up, and store and retrieve. Check identity and original roll after each transition.
- Test missing persistence records in a disposable copy. Verify that save integrity and existing inventory survive and document behavior after disabling the mod.

## Manual multiplayer scenarios

Begin after the single-player prototype is stable. Record host, each client, game and mod versions, and the result of each observed transition. Two-, three- and four-player runs are blocked in this baseline by the single-player prerequisite, unverified synchronization and absence of an exercised test party.

- Generate enemy and chest loot on the host. Pick up generated weapons as host and as client. Compare displayed and effective stats across peers, and correlate logs for one roll and one effective result per item.
- Transfer weapons between players through drop/pickup and trade. Save as the receiving client, leave for single-player, restart, and join another host. Check the same item, ID and roll throughout.
- Exercise late join, disconnect and rejoin, duplicate delivery, and incompatible or missing mod versions. Verify pre-existing inventory and save integrity for everybody.

If multiplayer remains unavailable, record the exact limitation and obtain an explicit owner decision before declaring Phase 01 complete. Phase 02 requires owner approval.
