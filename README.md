# JSettlers macOS

**Unofficial macOS build (Apple Silicon) of [JSettlers / settlers-remake](https://github.com/paulwedeck/settlers-remake)** - an open source remake of
*The Settlers III*. Download the DMG, drag the app to Applications, play. **You do not need to install Java.**

> This project is not affiliated with, endorsed by or supported by Ubisoft, Blue Byte or the upstream JSettlers project.
> The game data (graphics and sound) of *The Settlers III* is **not included** - you need your own copy (see below).

Current version: **0.6.8-alpha** (alpha: expect bugs; saved games may become invalid in future versions).
See the [changelog](CHANGELOG.md) for everything that differs from upstream.

## What you need
- A Mac with **Apple Silicon** (M1 or newer). Developed and tested on macOS 27; other versions are untested.
- The game data of **The Settlers III**: the folders `GFX` and `SND` (and optionally `MAP`) of an original installation.
  The free demo of the Amazons also works. You do not have to run the original game, only copy these folders somewhere
  (the original game is a Windows game; installing it on a PC and copying the folders is enough).
  Tested with the GOG version 1.60 data.

## Installation
1. Download `JSettlers-macOS-v0.6.8-alpha-arm64.dmg` from the [Releases](../../releases) page.
2. Open the DMG and drag **JSettlers** to the **Applications** folder.
3. Start JSettlers. macOS may say the app is damaged or from an unidentified developer. It is not signed by Apple (it is signed ad hoc),
   so you have to allow it once. Do **one** of these:
   - Open **System Settings > Privacy & Security**, scroll down and click **Open Anyway** next to JSettlers; or
   - run in Terminal: `xattr -dr com.apple.quarantine /Applications/JSettlers.app`
4. At the first start the game asks for the folder of your Settlers III installation. Select the folder that contains `GFX` and `SND`.

## Files and settings
Everything the game writes is in `~/Library/Application Support/JSettlers`:

| What | Where |
|---|---|
| Settings (text size, tooltip and message positions) | `tweaks.properties` |
| Logs and replays of your games (please attach them to bug reports) | `logs/` |
| Your own maps (`.rmap`) | `maps/` |

`tweaks.properties` is created at the first start, every setting is explained in the file. Edit it, save it and restart the game.

| Setting | Default | Meaning |
|---|---|---|
| `font-scale` | 1.5 | size of the in-game texts (1.0 = original) |
| `tooltip-offset-x`, `tooltip-offset-y` | 32, 0 | tooltip distance from the cursor in pixels |
| `message-offset-x` | 50 | distance of the in-game messages from the right edge of the left panel in pixels |
| `jvm-options` | (off) | experimental Java options |

## Language
The game starts in **English**. To change the language open **Settings** in the main menu, choose a language in the **Language** list and click OK;
the menus switch immediately, no restart is needed. Available languages: **English** and **Czech (Čeština)**.
Texts that are not translated are shown in English. Translations are plain text files
(`labels_xx.properties`); contributions of other languages are welcome (see the [changelog](CHANGELOG.md) of 0.6.1).

## HD graphics (optional)
**Settings > HD graphics = Yes**, then restart the game (the default is No). At the first start the game enlarges the graphics of **your own** game files
(units, buildings, objects, terrain and icons) 2x on your computer. This takes a few minutes; close the window when it is done. The enlarged images are stored only
in `~/Library/Application Support/JSettlers/hd`; they are never part of this project or of the DMG. Delete that folder to start over.
If the app contains the AI engine ([Real-ESRGAN ncnn Vulkan](https://github.com/xinntao/Real-ESRGAN-ncnn-vulkan), MIT license) the enlarged images have
better colours, otherwise a built-in enlarger is used.

## Tips
- **Control + two-finger click** (the secondary click of your trackpad; with a mouse: Control + right click) = forced move: the selected units walk
  there and ignore enemies on the way (recall).
- **Option + two-finger click** = patrol between the current position and the clicked position.
- **Control groups:** select units and press **Control + 1** (to **9** and **0**) to store them in a group; press **1** (to **9** and **0**)
  to select the group again. It works for soldiers, thieves, pioneers, geologists and all other units, so a group of geologists can be called
  back with one key without selecting them one by one. A unit belongs to one group only (the last one it was stored in). Units that died are dropped from the group. A group is kept until you overwrite it
  (Control + number with nothing selected empties it); groups are not saved with the game. Buildings cannot be stored.
- **Peace time:** when creating a game (single player, or as the host of a multiplayer game) you can choose a peace time of 10 to 60 minutes. Nobody
  attacks until it is over; the countdown is shown at the top right, left of the zoom. It is not saved with the game. Thieves can be made during the
  peace time, but they steal nothing until it is over (then they carry out their order at once).
- **Automatic work area:** lumberjacks, stonecutters, fishers, waterworks, foresters, rice farms and beekeepers move their work area to the nearest
  work when nothing is left to do, so you do not have to click it again and again; farms and winegrowers return to their default area or move a bit
  to the side of an obstacle. You can still set the work area by hand. Farmers, winegrowers, rice farmers and beekeepers harvest ripe crops of
  former work areas first, so they do not rot.
- **Messages about missing workers:** if a building cannot be occupied you are told why: no tool, or no free settler (carriers reserved by the minimum
  carrier setting are not free). The same message appears if the barracks cannot arm soldiers because no free settler is left; barracks never take
  settlers from the reserved carriers.
- Thieves and geologists can be turned back into carriers (like pioneers) with a button in the selection panel; the converted units stay selected.
- The tool smithy and the weapon smithy show the finished products lying at the building. The tool smithy also produces shovels and hammers up to the
  numbers of diggers and bricklayers set in the settlers settings.
- **Diggers and bricklayers of a construction site:** the panel of a building under construction shows a spade (diggers) and a hammer (bricklayers)
  with `limit/total` (e.g. `4/6`: the site may use 4 of the 6 diggers you have) and arrows to change the limit. The number below in brackets, e.g. `(3)`,
  is how many workers really work on the site. If you change nothing, the workers are distributed automatically as before. In the settlers settings
  an **absolute** number of diggers or bricklayers makes free settlers become diggers or bricklayers until it is reached (the tool smithy makes the
  tools); with percentages the safety limit stays.
- **Settlers still to come:** residential buildings show *Remaining: n* (how many settlers will still leave the house), the barracks show
  *Free settlers: n* (how many can become soldiers).
- **Find a building:** a **two-finger click** (right click) on a building button in the build menu selects the nearest building of that type and
  centers the map on it; click again to go to the next one.
- **Q** saves the game and then leaves it (a second press leaves at once). Use the **Quit** button of the game menu to leave without saving.
- A plain two-finger click on a spot is the normal move command. A thief ordered next to a pile of enemy goods steals it and carries it home.
- The **zoom** is shown at the top right, left of the frame rate (100% = original size, one image pixel per screen pixel).
- Click on a message at the bottom of the screen to jump to the place it is about.
- LAN game: the host opens the LAN tab, clicks "Start local server" and creates a game; the others see it in the list.
  All players must use the same version (0.6.8-alpha changed the game logic, so it cannot play with older versions).
- **Player colors:** in the lobby (single player and LAN) every player has a **Color** selection in the last column of the player list; the colors
  are sent to the other players and used in the game. The preview map shows the numbers of the start positions.
- **Load a saved game in LAN:** the host opens the LAN tab, chooses **Load game** next to **New match** and selects a saved game. Position, nation and team
  are fixed by the save; human/computer can be changed. **Every player needs the same save file** (when one player saves in a network game, every
  computer saves it, so each player finds it in his own folder of saved games). A player who does not have the file gets a message instead of joining.
  Single player and multiplayer saves can be loaded in both. The list of games shows the date **and time** of a save; a save remembers the player colors.
- **Chat in network games:** press **Enter** (or click the chat button of the minimap) to write a message, **Enter** sends it, **Escape** cancels.
  The message appears for all players with the name and in the color of the sender.
- **Shared player (LAN only):** players who choose the same color **and** the same nation play together as one player and share the
  position.
- **Asian Gunpowder Maker and Cannon Hall:** the Gunpowder Maker (5 planks, 3 stones) turns coal and sulfur into gunpowder. The Cannon Hall (military
  buildings, 9 planks, 3 stones) makes **cannons** (3 planks, 8 iron, 6 gunpowder; a new cannon is loaded with 6 cannonballs) and **cannonballs** (3 iron and
  6 gunpowder make 6 balls, lying at the left edge of the building). In the panel of the Cannon Hall press the cannon or the cannonball button to order it;
  the button stays pressed until the product is finished. The cannons drive out of the open hangar at the front.
- **Cannons:** they are selected separately from soldiers. The panel shows the cannonballs of the cannon (up to 24); **Load** takes cannonballs lying within 12
  positions, **Unload** puts them down nearby. To load or unload, a cannon drives up **beside** the pile of cannonballs (not onto it) and turns towards it.
  Cannons shoot **only at enemy towers, big towers and castles**, never at soldiers, and **only at the tower you ordered**: with cannons selected, a
  two-finger click anywhere on the picture of an enemy tower (a red cross marks the target) makes them stop about 40 positions in front of it and shoot until it is destroyed (small tower: 4 cannonballs,
  big tower: 6, castle: 8; the soldiers come out alive). Then they **wait for your next order**; they never pick a new target by themselves, so you decide
  where the cannons attack next. A cannon turns towards the tower before it fires. A cannon outranges the bowmen of the towers, but it is weak against
  soldiers and cannot defend itself, so protect it. Nothing is shot during the peace time.
- **Cannon spacing:** cannons keep their distance from each other: a cannon that stands too close to another one (less than about 4 positions to the side,
  or 4 rows above or below) drives to a free place nearby, and cannons do not drive onto the place another cannon is heading for. It improves the
  movement of several cannons, but it is not perfect yet. The cannon drawing has wheels with metal rims while it drives and while it stands, as in the original.
- **Resources overview:** the numbers in the *Goods* tab count all material of your territory, including the material waiting in the input stacks of the buildings
  (e.g. logs in front of the sawmill). A piece is taken off the count when the worker of the building picks it up. Outside of your own territory
  no numbers are shown (as with the building counts of the build menu).
- **Production statistics:** the fourth sub-tab of the *Settlers* tab shows a graph of what your territory has really produced (materials that came with a
  conquered territory are not counted). At the bottom are only the materials your nation produces; click one to show or hide its curve (planks, stones and
  logs are shown at first). The value is in pieces per minute. Below the graph, **<** and **>** move the graph back and forward in time, **-** and **+** change the time
  range (10 minutes up to more than 10 hours). Hovering over the graph shows the exact values.
- **Tab names:** hover over a tab or sub-tab of the side menu to see its name (English and Czech).
- **Decorations and bubbles:** maps now show the decoration objects of the original maps (stumps, mushrooms, tufts of grass, flowers, bones, wrecks, ...). You can
  build on them (they disappear), only the big, medium and boundary stones block the way. Swamps have animated bubbles again.
- **Game statistics:** open the game menu (the computer button) and click **Statistics** (above **Save game**). The window shows the score of every
  player (total and its four parts: economy, settlement, army, mana) and a graph of the score during the game. A **right click** inside the window or
  the Statistics button closes it. At the end of the game the statistics fill the whole screen, with the tabs **Overview**, **Economy**, **Settlement**,
  **Army** and **Mana and spells**; every tab has a table of all players and graphs over the whole game. The score has no upper limit, the points are
  added up: economy = the value of everything produced (raw material 1 point, processed goods 2 to 3, iron, tools and weapons 4 to 5, gold and gems 6),
  settlement = territory, buildings and settlers, army = trained soldiers, cannons, killed enemies, conquered towers and destroyed enemy buildings,
  mana = produced mana, spells and soldier upgrades. The exact points are explained in the window. The statistics are saved with the game.
- **Material of a construction site:** the panel of a building under construction shows every material only once with its number (e.g. one icon for
  planks and one for stones), also for the big buildings (big residence, big temple, castle); more than 5 materials are shown in rows of 5.
- **Summon Stone (Asian spell):** the stones are placed only on free flat ground (grass, earth, desert, sand, flattened ground), never on mountains, in
  water or swamps, on trees, fields, roads, buildings, flags, piles of goods or other stones, and never right next to a building or another obstacle.
- **No soldier for a tower:** the message that no soldier is available to occupy a tower appears only when the whole search area was searched twice
  without finding a soldier (about 17 seconds), so it is no longer followed by a soldier who comes from far away.
- The upstream [manual](https://github.com/jsettlers/settlers-remake/wiki/JSettlers-Manual) describes the controls.

## Reporting bugs
Open an issue here and attach the log folder of the game in question (`~/Library/Application Support/JSettlers/logs/...`), tell us the game time
and the version shown in the top right corner of the game.

## What is different from upstream?
This build is [PR #92](https://github.com/paulwedeck/settlers-remake/pull/92) (Apple Silicon support, commit `47d1d4e`) plus the patches in
[`patches`](patches), listed in the [changelog](CHANGELOG.md): LAN multiplayer on macOS, readable bigger text, building costs in the build menu,
useful messages, correct game speed, better soldier behavior, fixes for the "Gifts of the gods" spell, end-of-game statistics,
the Amazon and Asian storage/market buildings, a language selection (English, Czech), thief fixes, a zoom indicator, control groups
(Control + number), a selectable peace time, optional HD graphics, an automatic work area, faster growth of crops, more messages
about missing tools and settlers, a much better LAN lobby (player colors, loading saved games, in-game chat, a shared player, the peace time
shown to all players), construction workers per site, settlers still to come, finding a building from the build menu, saving before the Q key leaves the game and
a fix for the black terrain, the Asian Gunpowder Maker, Cannon Hall and cannons that destroy the towers you choose (with spacing between the cannons),
a correct resources overview and building counts, production statistics, names of the menu tabs, the decorations of the original maps and animated swamp bubbles,
the native font of macOS in the whole game, new game statistics with a score (during the game and at the end), the material of construction sites shown once,
the Summon Stone spell only on free flat ground and a reliable message when no soldier can occupy a tower.

## Other platforms
Only the macOS build (Apple Silicon) is built and tested here. The patches change the shared game code and the desktop (Swing) user interface, so the
source code should also build for Windows and Linux with the normal upstream instructions, but this is untested. The Android app has its own menus:
the new lobby features (colors, loading a saved game, chat) do not appear there, and a 0.6.8-alpha network game is not compatible with other versions.

## Building it yourself
You need a Mac with Apple Silicon, git, Xcode command line tools and JDK 17 (`brew install --cask temurin@17`).

```
bash build-jsettlers-macos-dmg.sh
```

The script downloads the upstream source code, applies the patches, compiles the game, bundles Java and creates the DMG
(`~/JSettlers-build/dist`). The patches are embedded in the script and are also available as separate files in [`patches`](patches).
Every release also contains a ZIP with the complete, already patched source code (`JSettlers-macOS-vX.Y.Z-source.zip`).

## License and credits
- JSettlers / settlers-remake is released under the **MIT license** (see [LICENSE](LICENSE)). Authors: Paul Wedeck, Michael Zangl, Andreas Eberle,
  Andreas Butti and many other contributors. Apple Silicon support: Kev Zettler (PR #92).
- The patches and scripts in this repository are released under the same MIT license.
- The audio libraries (LGPL: JLayer, Tritonus, MP3SPI, VorbisSPI, JOrbis, J-Ogg) and the JAXB libraries are shipped as separate `.jar` files inside the app.
  The app also contains an OpenJDK runtime (GPL v2 with Classpath Exception). More details are in `THIRD-PARTY-NOTICES.txt` inside the DMG.
- *The Settlers* is a trademark of its owner; the game data is not distributed here.
