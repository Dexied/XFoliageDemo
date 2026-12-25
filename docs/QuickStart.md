# XFoliage Quick Start

This guide describes the XFoliage demo and the current Unreal Engine 5.9 plugin API. The plugin is sold separately on [Fab](https://www.fab.com/listings/2f78457b-a67a-4b1b-a43c-28c7c6cc9bac).

## 1. Create a foliage group

Create a Blueprint derived from `AXFoliageActor` (XFoliageActor), or place a native XFoliageActor in your level. Assign a static mesh and set suitable collision on that mesh/component for any trace-based interaction system.

| Setting | Purpose |
| --- | --- |
| Instance Static Mesh | The mesh rendered by the root HISM component. |
| Foliage Name | A display name for your gameplay/UI. |
| Max Instance Count | The maximum number of placement attempts; rejected surface traces may reduce the final count. |
| Max Spawn Radius | Maximum generation radius around the actor. Unreal distances use centimeters. |
| Initial Seed | Seed used by the generation random stream and instancing settings. |
| Min Scale / Max Scale | Uniform random scale range. |
| Align to Normal | Aligns placement to the traced surface normal. |
| Random Pitch / Yaw / Roll | Enables random rotation on each corresponding axis. |
| Find Place Object Types | The collision object types eligible for placement. |
| Ignore Landscape / Static Mesh / Skeletal Mesh | Rejects the corresponding placement surfaces when enabled. |
| Start Cull Distance / End Cull Distance | HISM distance-based culling settings. |
| XFoliage Instance Object Class | Optional custom instance UObject class; subclass the provided instance object to extend behavior. |

Click **Generate Foliage** in the actor's Details panel, or call **Generate Foliage** from a Blueprint. Generation clears and replaces the actor's existing instances. Test the surface filters and spawn count in the editor first.

## 2. Interact with a single instance

An XFoliageActor owns a HISM component and an array of instance objects. Identify the actor and the associated HISM instance index from your own collision or trace interaction.

Typical Blueprint or C++ interaction:

1. Validate the target actor and instance index with `IsInstanceValidAndVisible`.
2. Run the desired interaction on the authoritative server in a networked game.
3. Call `HideInstance` to hide the target, or `ShowInstance` to restore it.
4. Read custom gameplay state from the corresponding instance object if needed.

Use `CanShowInstance` to test nearby blocking actors before manually showing an instance, and `GetHiddenInstances` to query currently hidden indices. Treat indices as references to the current generated instance set rather than permanent resource IDs across regeneration.

## 3. Add health-based resources

Use a Blueprint derived from **XFoliageMiningActor** (`AXFoliageMiningActor`). It defaults to the mining instance object class, `UXFoliageMiningInstanceObject`.

- Set **Max Instance Health** to the starting health of each resource.
- From the server's interaction logic, call `ApplyInstanceDamage(DamageOwner, InstanceIndex, Damage)` on the mining actor.
- Use the returned remaining health to decide whether to hide the instance, award resources and schedule a respawn.
- The stock mining instance object resets health when its visibility-change logic restores the instance.

Applying damage alone does **not** implement a complete harvesting loop. Your game decides when to hide the depleted mesh, what resource is granted, and whether to schedule regeneration.

## 4. Configure regeneration

| Setting | Purpose |
| --- | --- |
| Respawn Time | Delay before the respawn becomes eligible. |
| Block Respawn Radius | Radius of the overlap test around the resource. |
| Block Respawn Actor Classes | Actor classes that prevent the resource from appearing while nearby; defaults include Pawn. |

For a depleted or collected resource:

1. Hide the instance.
2. Call `ActivateRespawnInstance` once for that hidden instance on the server.
3. The plugin creates a MassEntity for its respawn state. On expiry, it evaluates blocking actors and retries when the area is obstructed.
4. When the respawn check passes, the plugin shows the instance and releases its respawn state.

Use `DeactivateRespawnInstance` to cancel a scheduled respawn if your gameplay requires it. Do not repeatedly activate respawn for the same resource. In a development build, debug spheres can indicate blocked (red) and clear (blue) respawn checks.

## 5. Set up effects

Create a Data Asset based on **XFoliageEffectsData** (`UXFoliageEffectsData`). Set its show and hide FX assets and sound assets, along with **FX System Scale Multiplier**. Assign this asset to the foliage actor's **XFoliage Effects Data** property.

- Show/hide FX assets can be Niagara systems or legacy particle systems.
- Show/hide sounds use sound assets.
- Effects are spawned at the instance location when the corresponding show/hide function runs on a non-dedicated-server world. If your game needs immediate client effects, design the appropriate authoritative replication or multicast flow and verify it in multiplayer.

## 6. Multiplayer considerations

- Generate shared authoritative foliage on the server, or use pre-generated level instances.
- Perform damage, hide/show, and respawn state changes on the server.
- Instance transforms, visibility and mining health are replicated via registered subobjects.
- The exposed `Multicast_ShowInstance` and `Multicast_HideInstance` functions use unreliable multicasts; they are not a replacement for authoritative persistent state.
- Test harvest/respawn events with at least two PIE players, and verify late joins and relevancy changes in your game's actual network configuration.

## Key classes

| API class | Role |
| --- | --- |
| `AXFoliageActor` | Core actor: generation, HISM instance data, visibility, respawn and replication. |
| `UXFoliageHISMComponent` | Specialized Hierarchical Instanced Static Mesh component that maintains instance object data during edits. |
| `UXFoliageInstanceObject` | Extendable per-instance UObject: transform and visibility state. |
| `AXFoliageMiningActor` | Foliage actor configured to use health-based mining objects. |
| `UXFoliageMiningInstanceObject` | Per-instance mining health, damage and visibility-driven health updates. |
| `UXFoliageEffectsData` | Data asset for show/hide visuals and sounds. |

## Troubleshooting

| Problem | Check |
| --- | --- |
| Demo cannot open because the XFoliage module is missing | Install a licensed version matching the engine, check plugin enablement, and rebuild the C++ demo modules if prompted. |
| Nothing generates in the editor | Assign a static mesh, check spawn radius and actor height, ensure the underlying surface has collision and is not rejected by the placement filters. |
| Fewer instances than requested | Placement may reject traces; check the supported surface types and filters. |
| Resource health decreases but the mesh remains visible | Handle depletion in your gameplay implementation and call `HideInstance`. |
| Hidden resource does not return | Ensure `ActivateRespawnInstance` was called, check the respawn delay and blocking classes/radius, and verify that the actor and required engine plugins are enabled. |
| Clients disagree about state | Verify the interaction and regeneration are performed on the server and that replicated actors are relevant to clients. |

For more support, join the [DEXIED Discord](https://discord.gg/mqV52Qf).