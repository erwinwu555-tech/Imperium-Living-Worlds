# RimWorld Mod Source Architecture Review

Research date: 2026-12-30. All observations below are from publicly accessible GitHub source files, **not** just mod descriptions. These are architectural references, **not copied code**, and they do not establish RimWorld 1.7 compatibility.

## 1. RimCities — staged city map generation

- Source: [GenStep_Fields.cs](https://github.com/rvanasa/rimworld-cities/blob/dacc3bacc429d3c1045112a8d815073b838c6839/Source/Map/GenStep/GenStep_Fields.cs)
- Source: [GenStep_Sidewalks.cs](https://github.com/rvanasa/rimworld-cities/blob/dacc3bacc429d3c1045112a8d815073b838c6839/Source/Map/GenStep/GenStep_Sidewalks.cs)
- Verified: individual generator stages are derived from RimWorld GenStep/GenStep_RectScatterer and work with a map stencil; field generation selects a plant Def and applies randomized growth/age; sidewalk steps validate candidate cells before changing terrain.
- Implication: Implement **modular and deterministic map reconstruction** stages: terrain -> roads -> districts -> buildings -> visual population. Each building record needs a stable identity and a generation revision.
- Do **not** copy its scattered generation as a substitute for persistent city history. Imperium needs deterministic replay of saved placements and later changes, not random rerolls at every visit.

## 2. Fluffy's Blueprints — small, serializable building descriptors

- Source: [BuildableInfo.cs](https://github.com/fluffy-mods/Blueprints/blob/dd90d34695dee6566ab62b43f6f4607bdb63fe2b/Source/BuildableInfo.cs)
- Source: [Blueprint.cs](https://github.com/fluffy-mods/Blueprints/blob/dd90d34695dee6566ab62b43f6f4607bdb63fe2b/Source/Blueprint.cs)
- Verified: BuildableInfo includes ThingDef/TerrainDef, Stuff, position, rotation and Scribe-based serialization. Placement distinguishes valid/invalid/already placed sites.
- Implication: Store a stable per-building descriptor `(buildingId, defName, stuffDefName, x, z, rotation, constructionState, revision)`. Preserve road/terrain as separate data. Before reconstructing, check bounds, placement conflicts, mods/Defs that are missing, and whether that record is already placed.
- Avoid claiming these descriptors can restore all special buildings: inventories, powered networks, bills, linked systems and other Mod-specific ThingComps can require custom adapters or preservation in an actual map.

## 3. Colony Manager Redux — separate planning from execution

- Source: [ManagerJob.cs](https://github.com/ilyvion/colony-manager-redux/blob/ede86a1bfc4b8339d421a86c5cf14462b3d6660b/Source/ColonyManagerRedux/ManagerJobs/ManagerJob.cs)
- Source: [ManagerJob_Production.cs](https://github.com/ilyvion/colony-manager-redux/blob/ede86a1bfc4b8339d421a86c5cf14462b3d6660b/Source/ColonyManagerRedux.Managers/ManagerJobs/ManagerJob_Production.cs)
- Verified: generic manager jobs distinguish a **gather phase** from an **execute phase**. The gather phase analyzes candidates without modifying the game; execute applies decisions. Production management defines explicit decisions including none/create/activate/suspend and pure testable functions.
- Implication: Imperium should use `Observe -> Propose -> Validate approval and resources -> Commit -> Execute -> Audit`. Keep the planning phase read-only, bounded and separately testable. Every proposed task needs a stable order ID to prevent repeated execution on reload.

## 4. Vanilla Expanded Framework and Outposts Expanded — abstract off-map production

- Source: [Outpost.cs](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/blob/ca967f68e1826f968a486006fd9e7e428e4b52be/Source/Outposts/Outpost/Outpost.cs)
- Source: [Outpost_Deliveries.cs](https://github.com/Vanilla-Expanded/VanillaExpandedFramework/blob/ca967f68e1826f968a486006fd9e7e428e4b52be/Source/Outposts/Outpost/Outpost_Deliveries.cs)
- Source: [Outpost_Farming.cs](https://github.com/Vanilla-Expanded/VanillaOutpostsExpanded/blob/2b4d6869398719fd071f1e6186473b3433dd95b1/1.6/Source/VOE/Outpost_Farming.cs)
- Verified: Framework Outpost derives from MapParent and tracks occupants, contained items, and ticks until production. TickInterval advances a production timer, then calls Produce; output is passed through Deliver. Delivery modes include direct placement, pack animals, storage and pods. Farming specializes production yields from crop properties and plant skill.
- Implication: Imperium's city simulator should settle **interval-based production** independently of full Pawns. It must *improve* on an abstract outpost by supporting replayable buildings, city-specific **ledger inventories**, and an explicit shipment ledger that preserves intercity transit time and loss.
- Do **not** reuse Framework's particular immediate-delivery behavior as our intercity conservation protocol. Do **not** assume its Pawn-occupant architecture fits the user-selected abstract ordinary population; maintain stable key characters separately from population aggregates.

## 5. The Imperium design synthesis

### Authoritative records

- `CityRecord`: world tile, ownership, governance mode, simulation checkpoint, schema revision.
- `BuildingRecord`: stable building ID, Def/material, position, orientation, completed/under-construction status; journaled changes since last map state.
- `PopulationAggregate`: total population by relevant demographic and role buckets, random display-Pawn seed per visit, not every citizen's live Pawn.
- `PersistentCharacter`: player pawn, governor, noble, military commander, important prisoner, named quest/relationship figure. Preserve stable identity and relevant attributes/relationships; exact Verse integration requires testing.
- `CityInventoryLedger`: available, reserved, materialized and in-transit states. Never double count.
- `ConstructionPlan`: read-only proposed changes, approval version, cost and execution log.
- `ShipmentRecord`: origin, destination, cargo ownership, departure, ETA, loss/resolution status and transaction ID.

### Key characters versus ordinary population (user decision)

**Persist only key individuals across dormant cities, while keeping player-owned colonists as their original, fully persistent Pawns.** Ordinary visible NPC residents are temporary representations of the population aggregate; they may be generated on entry and safely retired after a verified transition. Never silently discard active colonists, pawns in caravans, quest participants, key prisoners, significant family/relationship participants or unresolved combatants. Promotion from ordinary NPC to a key character must be supported when a person is recruited, appointed or becomes important to a quest or relationship. Identity must never be duplicated across active maps.

### Active versus dormant cities

- Active/direct colony: valid game map and real hauling; do not force-unload vanilla active colony before proven safe.
- Autonomous active city: blueprint and residents reconstructed on demand; automated delivery from the same city-owned inventory ledger.
- Dormant city: no full Pawn pathfinding; batch production, population, approved building progress and physical shipment records.
- Enter: validate save schema -> obtain map ownership lease -> reconcile ledger -> reconstruct buildings and roads idempotently -> instantiate ordinary residents within performance budget -> attach stable key characters.
- Exit: only if safe -> audit entities/transactions -> reconcile map deltas -> persist key people and buildings -> convert ordinary residents to aggregates -> checkpoint simulation. If unsafe, keep the map loaded instead of silently discarding data.

### Priority validation plan

1. Independent domain tests: ledger conservation; order ID idempotency; population counts and character promotion; building replay; time-slice determinism.
2. RimWorld 1.7: two-map vanilla clean-save trials; city entry/exit and reload, no duplicated goods/Pawns, stable buildings across repeated entry.
3. Special cases: mods with unavailable ThingDefs; quest characters; pawns in caravans; temporary visitors; WorkTables and ThingComps; destruction and injuries.
4. Stress test active maps, visible citizens and dormant cities separately. No unsupported TPS or city-count guarantee.

## 6. Licenses and code usage

A public source repository is not automatically permission to copy source. Audit each upstream repository's current license and dependencies before reuse. The approach here is **architecture study + original implementation**, without copying code into Imperium. Explicitly credit conceptual references in documentation and record any future adopted code, attribution and license compliance.

## Not yet implemented

This document describes reviewed upstream techniques and an implementation plan, not completed Imperium gameplay. Building reconstruction, abstract warehouse, automatic delivery, ephemeral citizens and full inactive-city simulation remain pending.
