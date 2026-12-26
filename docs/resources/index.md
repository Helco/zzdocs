# Resource formats

| File | Contents | Related data |
| --- | --- | --- |
| [SCN](SCN/index.md) | Scene layout, actors, triggers, sounds and effects | [World geometry](BSP.md) and [models](DFF.md) |
| [BSP](BSP.md) | World geometry and collision | [RenderWare streams](RWBS/index.md) |
| [DFF](DFF.md) | Meshes, materials, collision, skins and bones | [RenderWare streams](RWBS/index.md) |
| [SKA](SKA.md) | Skeletal animation, stored outside the RenderWare stream format | [Actor definitions](AED.md) |
| [AED](AED.md) | Body and wing models with their animations | [DFF](DFF.md) and [SKA](SKA.md) |
| ED | Effect descriptions | [Effects in a scene](SCN/SCN_Effect.md) |
| [FBS](FBS/index.md) | Database tables, including gameplay scripts | [Script language](../internal/Scripts.md) |
| [DAT](DAT.md) | Saved game state | [Global variables](../internal/GlobalVars.md) |

## CFG

The extension covers three incompatible formats.

| File | Purpose |
| --- | --- |
| `Configs/game.cfg` | Game settings and input bindings |
| [System/map.cfg](CFG/CFG_Map.md) | Map markers |
| [System/ai.cfg, net.cfg and wizform.cfg](CFG/CFG_Vars.md) | Numeric game variables |

## RAW

The [map display](CFG/CFG_Map.md#ingame-display) uses a RAW image to associate pixels with world sections.
