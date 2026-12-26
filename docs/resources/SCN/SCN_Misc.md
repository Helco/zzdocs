# Misc

## Format

On Steam build 743506, three `zstring` values precede the packed settings. They give the world filename, world directory (`..\Resources\Worlds\`) and texture directory (`..\Resources\Textures\Worlds\`), in that order.

Offsets are decimal bytes from the end of the third string. Floats are little-endian IEEE 754 single precision. There is no padding after the fog mode.

| Fog off | Fog on | Storage | Field |
| --- | --- | --- | --- |
| 0 | 0 | 4 floats | Ambient RGBA for lit actors. Prelit world surfaces may be unaffected |
| 16 | 16 | 3 floats | Initial camera position |
| 28 | 28 | 3 floats | Initial camera direction |
| 40 | 40 | 4 bytes | Clear color, RGBA |
| 44 | 44 | 1 byte | [Fog mode](#fog-type) |
| absent | 45 | 4 bytes | Fog color, RGBA |
| absent | 49 | float | Linear fog start distance |
| 45 | 53 | float | Exponential fog density |
| 49 | 57 | float | Far clip distance and linear fog end |

## Fog type

Mode 0 disables fog. Modes 1, 2 and 3 select linear, exponential and exponential squared fog respectively.

The block occupies **53 bytes** with fog disabled and **61 bytes** otherwise. When switching across zero, insert or remove the eight optional bytes before density. Keep density and far clip in both cases. The camera sets its near clip separately to 0.1.

## Runtime interpretation

The gameplay camera can override the initial frame. Use [entry triggers](SCN_Trigger.md) for player placement. A depth-only clear leaves the color buffer untouched, so hiding a backdrop may still leave the clear color invisible.

Steam 743506 trace points in `zanthp.exe` (virtual addresses) include the Misc dispatcher at `0x552D5E`, ambient light at `0x5527D1`, camera setup at `0x550B1D`, fog at `0x4076CD` and the clear decision at `0x555A3A`.
