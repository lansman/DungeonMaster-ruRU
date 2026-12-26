# DungeonMaster Russian localization

A cumulative contribution for [DungeonMaster by Malk_Dev](https://www.curseforge.com/wow/addons/dungeonmaster). The patch applies to [DungeonMaster 2.4.1, CurseForge file 10458296](https://www.curseforge.com/wow/addons/dungeonmaster/files/10458296). This repository holds the translation patch for review. Malk_Dev maintains the addon.

The patch covers quest details, NPC and object names, prequest routes, flight masters and destinations, boss names, tactical hints, and quest-title fallbacks while client data loads. It includes a tooltip separator compatible with the Cyrillic font and the prequest button's text fitting. Identifiers used for routing, flight selection, encounter matching and saved progress remain in their original language.

The game-data translations draw from [QuestieDB's Russian lookups and client traces](https://github.com/Questie/QuestieDB/tree/f310acfb7b5ab4b07231596264d84e75794ecbc8/l10n/Forever) under GPL-3.0. Additional Forever-specific names without a Russian source use editorial translations. The original addon and its license are credited above. See LICENSE.

To review the changes against the packaged release, extract the ZIP, normalize the affected Lua and TOC files to LF, and run these commands from the directory containing DungeonMaster:

```sh
git apply --check /path/to/DungeonMaster-ruRU.patch
git apply /path/to/DungeonMaster-ruRU.patch
```

The main branch carries the cumulative patch. The same link can be used to review subsequent corrections.
