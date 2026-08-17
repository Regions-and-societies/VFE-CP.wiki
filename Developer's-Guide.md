# Developer's Guide

VFE-CP is the reference implementation of a **typed world-object adapter** for Regions and Societies. It is deliberately tiny — one adapter class, one registration line, one debug action — and exists as much to be copied as to be run. If you maintain a mod that adds custom `WorldObject` subclasses and want Regions and Societies to classify them correctly, this page shows the whole pattern.

The integration surface it consumes lives in Regions and Societies core, namespace `RegionsAndSocieties.Integration`.

## Architecture

```
VFECPMod (Mod ctor)
  └─ WorldObjectAdapterRegistry.Register(new VfeAdapter())
        └─ VfeAdapter : WorldObjectAdapterBase
              └─ TryClassify: obj is VEF.Planet.MovingBase → WorldObjectKind.Caravan
```

The patch binds the 1.6 framework assembly (`VEF.dll`) **directly** — the `is` check is a compile-time fact. When the framework renames or moves a type, the patch fails to compile instead of silently misclassifying at runtime. Prefer this over reflection/string type-name profiles whenever you can take the assembly reference.

## `VfeAdapter : WorldObjectAdapterBase`

Source: [`Source/VfeAdapter.cs`](https://github.com/Regions-and-societies/VFE-CP/blob/main/Source/VfeAdapter.cs)

### `AdapterId`

```csharp
public override string AdapterId { get; }   // → "vfe"
```

Stable machine identifier for the adapter. Used by core for logging and diagnostics. Must be unique across all registered adapters.

### `DisplayName`

```csharp
public override string DisplayName { get; } // → "Vanilla Factions Expanded"
```

Human-readable name shown in core's diagnostics output.

### `Priority`

```csharp
public override int Priority { get; }       // → 120
```

Position in the priority-ordered adapter set; higher-priority adapters are consulted first. `120` is the same slot core's old reflection profile for VFE occupied (the separate `121` Medieval slot is subsumed — see `TryClassify` below). Pick a value that does not collide with adapters your mod may coexist with.

### `IsActive`

```csharp
public override bool IsActive { get; }
```

Gates the adapter on the target mod actually being loaded. Computed once at static init:

```csharp
private static readonly bool Active =
    ModsConfig.IsActive("OskarPotocki.VanillaFactionsExpanded.Core");
```

When the target mod is absent, the adapter stays registered but dormant — core skips it entirely.

### `TryClassify`

```csharp
public override bool TryClassify(WorldObject obj, out WorldObjectKind kind)
```

| Parameter | Type | Description |
|---|---|---|
| `obj` | `RimWorld.Planet.WorldObject` | The world object core is asking about. |
| `kind` | `out RegionsAndSocieties.Integration.WorldObjectKind` | The resolved classification; `WorldObjectKind.Unknown` when the adapter does not claim the object. |

**Returns:** `true` if this adapter claims the object (and `kind` is set), `false` to pass to the next adapter in priority order.

The whole VFE implementation:

```csharp
public override bool TryClassify(WorldObject obj, out WorldObjectKind kind)
{
    kind = WorldObjectKind.Unknown;
    if (obj is VEF.Planet.MovingBase)
    {
        kind = WorldObjectKind.Caravan;
        return true;
    }
    return false;
}
```

One typed check replaces core's two old string profiles: `VFEMedieval.MerchantGuild` derives from `VEF.Planet.MovingBase`, and the only reason Medieval 2 ever had a separate profile was that a string exact-type rule cannot match subclasses. The `is` check covers VFE Core, Medieval 2, and any future module's moving base in one rule.

**Claim narrowly.** The adapter deliberately has no namespace fallback: `VEF.Planet` contains nothing else this mod should claim, and an unmatched future VEF world object announces itself through core's unknown-object logging instead of being silently miscategorised. Write your own adapters the same way — claim exactly the types you understand, return `false` for everything else.

## Registration — `VFECPMod`

Source: [`Source/VFECPMod.cs`](https://github.com/Regions-and-societies/VFE-CP/blob/main/Source/VFECPMod.cs)

```csharp
public class VFECPMod : Mod
{
    public VFECPMod(ModContentPack content) : base(content)
    {
        WorldObjectAdapterRegistry.Register(new VfeAdapter());
        Log.Message("[RegionsAndSocieties.VFECP] Registered the Vanilla Factions Expanded adapter (priority 120).");
    }
}
```

Registration happens in the `Mod` constructor. The patch declares `<loadAfter>` on `RegionsAndSocieties.Core` in About.xml, so core's constructor has already initialised the adapter registry by the time this runs. `Register` merges the adapter into the priority-ordered set. This registration is the entire integration — core carries no VFE knowledge of its own.

**Checklist for your own compat patch:**

1. Reference `RegionsAndSocieties.Core`'s assembly and (ideally) the target mod's assembly directly.
2. Subclass `WorldObjectAdapterBase`; implement `AdapterId`, `DisplayName`, `Priority`, `IsActive`, `TryClassify`.
3. Register in your `Mod` constructor; declare `<loadAfter>` on `RegionsAndSocieties.Core` and the target mod.
4. Gate `IsActive` on `ModsConfig.IsActive(<target packageId>)` so the patch is inert without its target.

## Which VFE modules need adapters (and which don't)

Verified by reflection over the 1.6 assemblies: only the framework's `MovingBase` family requires classification. VFE Empire ships Honor types, Classical nothing world-object-shaped, Deserters only `SitePartWorker`s, Tribals only a `ThingComp`, Insectoids 2 only a `SitePartWorker`. Their faction bases are plain vanilla `Settlement` objects with modded defs, which core's vanilla adapter already classifies. Do not ship speculative profiles for mods that add no world objects.

## Debug validation

Source: [`Source/DebugActions_VFECP.cs`](https://github.com/Regions-and-societies/VFE-CP/blob/main/Source/DebugActions_VFECP.cs)

```csharp
[DebugAction("Regions and Societies", "R&S VFE-CP: world-object dump",
    actionType = DebugActionType.Action,
    allowedGameStates = AllowedGameStates.PlayingOnMap | AllowedGameStates.PlayingOnWorld)]
private static void VfeObjectDump()
```

Dumps every `VEF.Planet.MovingBase` on the world map with its type, tile, resolved `WorldObjectKind`, and faction to the log. Runnable headlessly (via `run_debug_action`) to verify classification parity. Sample output:

```
--- VFE-CP world-object dump ---
  VFEMedieval.MerchantGuild                tile=10432   kind=Caravan    faction=Kingdom of Aleria
1 VFE moving base(s). Other VFE modules ship no world objects (their bases are vanilla settlements).
```
