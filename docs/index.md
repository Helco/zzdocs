# ZanZarah knowledge base

This reference documents the file formats and engine behavior of *ZanZarah: The Hidden Portal* (Funatics, 2002). Its long-term goal is to support an independent implementation of the engine.

## Start with a question

| Question | Start here | Follow the data |
| --- | --- | --- |
| Where does an NPC get its dialogue? | [NPC fields](resources/FBS/fb0x05.md) | [Scripts](internal/Scripts.md) and [dialogue records](resources/FBS/fb0x06.md) |
| What happens when a duel ends? | [Fight](internal/script%20commands/fight.md) | [Scene triggers](resources/SCN/SCN_Trigger.md) |
| How do I identify a fairy, spell or item? | [CardId](internal/CardId.md) | [Database](resources/FBS/index.md) and [save files](resources/DAT.md) |
| How does the game draw a scene? | [Scene sections](resources/SCN/index.md) | [Camera and fog](resources/SCN/SCN_Misc.md), [render order](internal/RenderOrder.md) and [render states](internal/RenderStates.md) |
| Where are meshes and animations stored? | [Resource formats](resources/index.md) | [RenderWare streams](resources/RWBS/index.md) and [skeletal animation](resources/SKA.md) |

## Reading the evidence

Build-specific observations identify the tested version. An executable address is meaningful only for the corresponding image. Keep unknown fields intact when editing a file. The [historical status table](Status.md) records progress on the original tools.

## Credits

Earlier research includes [The GTA Modding Wiki](http://www.gtamodding.com) and [Dmitry "kabbi" Kabak's tools](https://github.com/kabbi/zanzarah-tools).
