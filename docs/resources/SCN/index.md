# Basic information

The scene format contains all gameplay-specific informations about a world the player might travel. This also includes all duel arenas where the player is controlling a fairy instead of Amy. <br/>
This does not include any form of geometry, which would be stored in [BSP](../BSP.md) and [DFF](../DFF.md) files.

## General format

* The scene format consists of several sections each of which may only occur once in the file and each of which has its own binary format.
* Each sections starts with a section name as a *zstring* and its size is determined by its content.
* A section name is always contained in brackets ```[...]```
* The first section name to occur is ```Scenefile``` which does not have any further content.
* The last section name is ```EOS``` which also does not have any further content.
* Many sections contain an structure array whose count is the first unsigned 32bit integer in the section content.
* The following sections may occur:

## Sections

|             Link             |      Name(s)      | Description |
|:----------------------------:|:-----------------:|-------------|
| [ [x] ](../../internal/ZZVersion.md) | Version           | information about build version, date/time, author, release country...|
| [Misc](SCN_Misc.md)            | Misc              | World paths, ambient light, initial camera, fog and clipping |
| [WaypointSystem](SCN_WaypointSystem.md)  | WaypointSystem    | __mostly unknown__ information about the waypoints |
| [Dataset](SCN_Dataset.md)         | Dataset           | various gameplay information like scene id or name |
| -/-                          | SceneOrigin       | A vector to the middle of the world |
| [Backdrop](SCN_Backdrop.md)        | Backdrop          | A specifier about the background of the scene |
| [Light](SCN_Light.md)           | Lights            | A collection of light information |
| [FOModel](SCN_FOModel.md) | FOModels <br/> FOModels_v2 <br/> FOModels_v3 <br/> FOModels_v4 | A collection of optional models |
| [Model](SCN_Model.md) | Models <br/> Models_v2 <br/> Models_v3 <br/> Models_v4 | A collection of important models |
| [DynamicModel](SCN_DynamicModel.md)    | DynamicModels     | A collection of apparence-changing models |
| [Trigger](SCN_Trigger.md)         | Triggers          | A collection of triggers |
| [Sample](SCN_Sample.md) | Samples <br/> 2DSamples_v2 | A collection of 2D samples |
| [3DSample](SCN_3DSample.md)        | 3DSamples_v2      | A collection of 3D samples |
| [Effect](SCN_Effect.md) | Effects <br/> Effects_v2 | A collection of effects |
| [VertexModifier](SCN_VertexModifier.md)  | VertexModifiers   | __mostly unknown__ collection of vertex modifiers |
| [TextureProperty](SCN_TextureProperty.md) | TextureProperties | Footsteps applicable to certain textures |
| [Behavior](SCN_Behavior.md)        | Behaviors         | collection of Behaviors tied to models |
| [Scene](SCN_Scene.md)           | Scene             | __completly unknown__ collection about scene items |
| -/-                          | SoundProvider     | An unused specifier (32bit uint) about some kind of sound settings |
| [AmbientSound](SCN_AmbientSound.md)    | AmbientSound      | A specifier about the ambient sounds |
| [Music](SCN_Music.md)           | Music             | A specifier about the music |
