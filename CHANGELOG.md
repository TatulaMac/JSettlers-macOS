# Changelog

All notable changes of **JSettlers macOS** compared to upstream
[settlers-remake](https://github.com/paulwedeck/settlers-remake) are listed here, newest version first.
The version numbers are specific to this macOS build; upstream does not number its versions (it only shows the git commit).

## [0.6.8-alpha] - Game statistics with a score, native font, fixes for construction sites, the stone spell, soldiers and cannons

Same upstream base as before ([PR #92](https://github.com/paulwedeck/settlers-remake/pull/92), commit `47d1d4e`). New patches: `64-construction-materials-row.patch`,
`65-stone-spell-placement.patch`, `66-soldier-warning-full-search.patch`, `67-game-statistics.patch`. Changed patches: `05-font-quality-and-size.patch`
(native font in the whole game) and `58-cannon-no-auto-target.patch` (choosing the target of the cannons). The other patches only have new line numbers.

**Compatibility:** the game logic changed (statistics, stone spell, soldier search), so **all players of a LAN game must use 0.6.8-alpha**. Saved games of
older versions can still be loaded (the new statistics start in them at the moment of loading); saved games made with 0.6.8-alpha should not be loaded
by older versions.

### Added
- **Game statistics with a score** (patch 67): the old end-of-game statistics were sparse and partly wrong (for example the mana counter went back to the
  current stock after every spell). They are replaced by new statistics:
  - **During the game:** the game menu (the computer button) has a new button **Statistics**, directly above **Save game**. It opens a window over the map
    with the score of every player (total, economy, settlement, army, mana, state) and a graph of the total score during the game. The window keeps clear of
    the left panel; a right click inside it or the Statistics button closes it, and the map cannot be moved or clicked through the window.
  - **At the end of the game:** the statistics fill the whole screen on the normal menu background, with the tabs **Overview**, **Economy**, **Settlement**,
    **Army** and **Mana and spells**. Every tab shows a table of all players and graphs over the whole game (also when a value stayed at zero); one click
    switches the tab. The button at the bottom goes back to the main menu.
  - **Values:** produced goods by groups (wood and stone, food and drinks, coal, ores and sulfur, iron, tools and weapons, gold and gems; every good is in one
    group only), territory, buildings, settlers, buildings built and lost, current army, trained soldiers, cannons, lost units, killed enemies, conquered
    towers, destroyed enemy buildings, produced and available mana, spells cast and soldier upgrades. The values are recorded every 10 seconds (one point
    of the graphs every 30 seconds) and saved with the game.
  - **Score:** it has no upper limit; the points are added up. Economy: every produced good by its value (raw material 1 point, processed goods 2 to 3, iron,
    tools and weapons 4 to 5, gold and gems 6). Settlement: 1 point for 10 positions of territory, 15 for a building, 5 for a settler. Army: 15 for a
    trained soldier, 40 for a cannon, 20 for a killed enemy, 150 for a conquered tower, 40 for a destroyed enemy building, 5 for every unit of the current
    army. Mana: 8 for a produced mana, 40 for a spell, 60 for a soldier upgrade. The explanation is shown in the window (English and Czech). The economic part
    is prepared for a later economic game mode.
  - The game menu was rearranged: game speed and music at the top, then **Statistics**, **Save game**, **Quit** and **Cancel** one below the other with the
    same spacing.

### Changed
- **Native font in the whole game** (patch 05): all texts (in the game, in the statistics and in the menus) use the native font of macOS, rendered in the
  real pixel size, so they are sharp on Retina screens and have smooth edges. Sizes and colors are unchanged (the in-game texts are still 50 % bigger,
  setting `font-scale`).
- **Material of a construction site** (patch 64): a building under construction shows every material only once with its number (e.g. *planks 12, stones 15*).
  Before, big buildings (e.g. the big residence of the Egyptians, the big temple, the castle) sometimes showed the same material several times (*planks,
  stones, stones, stones*) and the row grew out of the panel. Buildings that need more than 5 different materials show them in rows of 5.
- **Summon Stone** (Asian spell, patch 65): the stones are placed only on free flat ground (grass, earth, desert, sand, flattened ground). Before, the spell
  placed stones almost everywhere, also on mountains (where they blocked the mines), in water and on trees. Now no stone is placed on mountains, in water,
  rivers, swamps or snow, on roads, trees, fields, vines, rice, beehives, buildings, construction sites, flags, piles of goods or other stones, on units, or right
  next to a building or another obstacle (so a stone never closes a passage or the door of a building). The spell is still available to the same nation as before.
- **Message "no soldier available"** (patch 66): the message that a tower cannot be occupied because no soldier is available appears only after the whole
  search area around the tower was searched twice without a result (about 17 seconds). Before, it often appeared and a soldier from far away came a moment later.

### Fixed
- **Choosing the target of the cannons** (patch 58): with cannons selected, a two-finger click on an enemy tower, big tower or castle was accepted only on a
  few positions of the building (about 1 click in 40 worked); the cannons drove to the building without shooting and were destroyed. Now a click anywhere on
  the picture of the building is accepted, and the red cross that marks the target is drawn over the building, so it is always visible.

### Known problems
- Cannons can still overlap a little when they are very close (see 0.6.7-alpha); this will be tuned further.

## [0.6.7-alpha] - Resources and statistics, map decorations, better cannon control

Same upstream base as before ([PR #92](https://github.com/paulwedeck/settlers-remake/pull/92), commit `47d1d4e`). New patches: `52-material-counts-display.patch`,
`53-building-counts-refresh.patch`, `54-goods-overview-own-territory-only.patch`, `55-map-decorations.patch`, `56-swamp-bubbles.patch`,
`57-production-statistics.patch`, `58-cannon-no-auto-target.patch`, `59-unit-spacing.patch`, `60-tab-tooltips.patch`, `61-cannon-load-from-side.patch`,
`62-cannon-aim.patch`, `63-cannon-wheels.patch`.

**Compatibility:** the game logic changed (resource counting, cannon behavior), so **all players of a LAN game must use 0.6.7-alpha**. Saved games of older
versions can still be loaded (the production statistics start empty in them); saved games made with 0.6.7-alpha should not be loaded by older versions.

### Added
- **Production statistics** (patch 57): the fourth sub-tab of the *Settlers* tab (it was empty before) shows a graph of the production of your territory in
  pieces per minute (Czech: *ks/min*). Only what the buildings of your territory really produced is counted, not the material that came with a conquered
  territory. Under the graph there are only the materials your nation produces; a click shows or hides the curve of a material (planks, stones and logs at
  first). The arrows `<` `>` move the graph back and forward in time, `-` `+` change the time range (10 minutes up to more than 10 hours); the vertical
  axis adapts to the values, the horizontal axis shows the game time, and the mouse over the graph shows the exact values.
- **Decorations of the original maps** (patch 55): plants, tufts of grass, mushrooms, tree stumps, dead trees, cacti, bones, flowers, shrubs, reeds, wrecks and
  the grave are drawn again; before, the game ignored them. They are only decoration: you can build on them (they disappear) and units walk through them. The big,
  medium and boundary stones of the original maps (not minable) are drawn with their own pictures and block the way; the small stones do not. Wrecks may lie in the water.
  Maps that contain such objects (including your own maps from the original map editor) show them without any change.
- **Bubbles in the swamp** (patch 56): as in the original game, bubbles swell and burst in swamps and appear again a little further on. They are animated in a
  loose rhythm (pauses of 2 to 3 seconds, never more than 3 bubbles at the same time, a different speed for each bubble) so that it does not look mechanical.
  Every bubble appears at a swamp position that really exists, also in small swamps.
- **Names of the menu tabs** (patch 60): hovering over a tab or sub-tab of the side menu (Buildings, Goods, Settlers and their sub-tabs) shows its name, in English and Czech
  (other languages show the English names). The four empty buttons at the bottom have no name.

### Changed
- **Resources overview** (patch 52): the numbers in the *Goods* tab count **all** material of your territory, including material that waits in the input stacks
  of buildings (e.g. logs in front of the sawmill). A piece is taken off the count when the worker of the building picks it up. Before, the number was
  often lower than the real stock (e.g. 50 iron bars lying around, but fewer shown).
- **Resources overview only on your own territory** (patch 54): the numbers of the *Goods* tab are hidden when the shown position is not in your territory
  (e.g. when you look at an enemy territory), and all numbers appear at once when you are back on your own, as the building counts of the build menu already did.
  The counting by territory is not affected.
- **Cannons attack only the tower you choose** (patch 58): a cannon no longer looks for the next tower by itself. After its target was destroyed (or conquered)
  it waits for your next order. Before, several cannons spread their fire over all the towers in range and were destroyed by the enemy.
- **Improved cannon movement** (patch 59): cannons keep their distance from each other (about 4 positions to the side, 4 rows up and down; the cannon
  drawing is wider than one position): a cannon that stands too close drives to a free place nearby and cannons avoid the destination of other moving cannons. Cannons
  also do not push each other away anymore. This is better than before, but cannons can still overlap sometimes; it will be tuned further.
- **Cannons load and unload from the side** (patch 61): a cannon drives up next to the pile of cannonballs, turns towards it and then loads or unloads, instead
  of driving onto the middle of the pile.
- **Cannons aim before they fire** (patch 62): the direction of a cannon is computed from the screen angle to the tower (before, the grid direction could be up to
  50 degrees off); the cannon turns, waits 0.7 seconds if it had to turn, and keeps the direction during the shot.
- **Wheels of the cannon** (patch 63): the cannon is drawn with the same wheels (wood with a metal rim) while it drives and while it stands still as in
  the firing animation; before, the simplified wooden wheels were shown until the first shot. The wheels turn while the cannon drives.

### Fixed
- **Building counts in the build menu** (patch 53): the numbers of built buildings did not go down when buildings were lost (pioneers of the enemy,
  loss of a tower and its territory); destroyed buildings are no longer counted, and the display is cleared when the shown position is no longer yours.

### Known problems
- Cannons can still overlap a little when they are very close, and a cannon may occasionally be turned in the wrong direction when it fires (the cannonball
  flies correctly); patches 59 and 62 reduce this but may not remove it completely.

## [0.6.6-alpha] - Asian Gunpowder Maker, Cannon Hall and cannons

Same upstream base as before ([PR #92](https://github.com/paulwedeck/settlers-remake/pull/92), commit `47d1d4e`). New patches: `37-gunpowder-maker-cannon-hall.patch`,
`38-cannon-hall-icons.patch`, `39-cannon-hall-worker.patch`, `40-gunpowder-worker.patch`, `41-gunpowder-worker-fallback.patch`,
`42-gunpowder-old-saves.patch`, `43-cannon-ammo-production.patch`, `44-cannon-hall-orders.patch`, `45-cannon-hall-fixes.patch`,
`46-cannon-units.patch`, `47-cannon-hall-hangar.patch`, `48-cannon-ammo-and-controls.patch`, `49-cannon-selection-and-log.patch`,
`50-cannon-hall-left-edge.patch`, `51-cannon-attack-on-towers.patch`.

The two Asian buildings that were missing from the game (the Gunpowder Maker and the Cannon Hall) work now, and the Asians can build **cannons** that
destroy enemy towers. The costs follow the original game as far as known; production times, ranges and the number of cannonballs per tower are our own balance.

**Compatibility:** new buildings, units and game commands were added, so **all players of a LAN game must use 0.6.6-alpha**. Saved games of older versions
can still be loaded (the new buildings only appear in new games, or when you build them); saved games that contain the new buildings or cannons should
not be loaded by older versions.

### Added
- **Gunpowder Maker** (Asian, patches 37, 40, 41, 42): a new building that turns coal and sulfur into gunpowder. It costs 5 planks and 3 stones, has its own
  worker (a settler with a headband, shown in the settlers statistics), takes coal and sulfur from the stacks on its left and puts the gunpowder on the stack
  on its right. Games saved by a test build in which the Gunpowder Maker still used a smelter show the new worker pictures; the worker never looks like a plain carrier.
- **Cannon Hall** (Asian, patches 37 to 39, 43 to 45, 47, 50): a new military building (9 planks, 3 stones). It has a worker who fetches the material from the
  stacks and carries it into the building (so production takes some time, not one second). It makes two products:
  - a **cannon**: 3 planks, 8 iron and 6 gunpowder; the cannon leaves the open hangar at the front of the building and is already loaded with 6 cannonballs;
  - a **batch of cannonballs**: 3 iron and 6 gunpowder make 6 cannonballs, which are put down at the left edge of the building (the cannons roll out on the other side).
  The flag of the building is on the same row, one position further left. Cannonballs on the ground lie in stacks of at most 6 (the picture of a stack has
  only 6 frames); the Cannon Hall does not start another batch while a pile of its cannonballs still lies at the building (the button cannot be pressed until the pile has been
  taken away by a cannon).
- **Orders of the Cannon Hall** (patches 38, 44, 48): the panel of the building has two buttons next to each other, a cannon and a cannonball, in the size of the
  material icons. A button is **pressed** while that product is ordered or being made and **springs back** when it is finished, as in the original game. Several
  orders can wait: press the cannon, then the cannonballs, and they are made one after the other.
- **Cannons** (patches 46, 48, 49): a new unit with its own pictures (it turns in 6 directions and has a firing animation). It has 250 health and no weapon to
  defend itself. Cannons are selected **separately** from soldiers (like ships); the selection panel shows the number of cannonballs it carries (up to 24) and, above
  the usual *Kill* and *Stop* buttons, **Load** and **Unload**: *Load* takes cannonballs lying on the map within 12 positions of the cannon, *Unload* puts them down
  on the nearest free place on the map. Cannons see farther than other units (50 positions) so that you can see where the balls hit.
- **Cannons destroy towers** (patch 51): a cannon shoots only at enemy military buildings that expand the borders: the small tower, the big tower and the castle.
  - When it stands still, has cannonballs and an enemy tower is 38 to 46 positions away, it shoots at the nearest one, again and again (one shot about every
    5 seconds, a cannonball flies in an arc), until the building is destroyed; then it looks for the next one in range.
  - **Right click on an enemy tower** (or castle) with cannons selected: the cannons do not walk to the building, they stop about 40 positions in front of it
    and start to shoot. A right click anywhere else is the normal move command; a cannon never fires while it walks.
  - **Cannonballs needed:** small tower 4, big tower 6, castle 8. The soldiers of a destroyed building come out alive. Damage is repaired when the building was not
    hit for 20 seconds, by one cannonball per minute. A conquered building starts without damage. Nothing is shot during the peace time.
  - **Balance:** the bowmen in a tower can shoot 25 positions far, measured from their place in the building (at most 10 positions from the door in all buildings of all
    nations). The cannon stays at least 38 positions from the door, so the bowmen of the attacked building can never hit it. The owner of the tower has to send soldiers
    against the cannon, and outside soldiers now treat a cannon as a military unit (they attack it from far away, not only when it stands next to them).
  Every cannon shoots on its own, so several cannons destroy a building faster.

### Changed
- The Cannon Hall writes `[CannonHall]` lines to the game log (what the worker waits for, deliveries, how long a job took). They help to find errors; please attach the log to bug reports.

## [0.6.5-alpha] - Construction workers, settlers info, black terrain fix

Same upstream base as before ([PR #92](https://github.com/paulwedeck/settlers-remake/pull/92), commit `47d1d4e`). New patches: `29-fix-black-terrain.patch`,
`30-construction-workers.patch`, `31-settlers-info-in-buildings.patch`, `32-peace-time-thieves.patch`, `33-find-building-from-menu.patch`,
`34-lobby-slots-available.patch`, `35-quit-key-saves-game.patch`, `36-workers-real-count.patch`. Changed patch: `25-shared-player-experimental.patch`
is now called `25-shared-player.patch` (the word "experimental" was removed from the patch, the tooltip and the documentation).

**Compatibility:** new game commands were added (the numbers of diggers and bricklayers of a construction site), so **all players of a LAN game must use
0.6.5-alpha**. Saved games of older versions can still be loaded; saved games made with 0.6.5-alpha should not be loaded by older versions.

### Added
- **Diggers and bricklayers of a construction site** (patches 30 and 36): the panel of a building under construction shows, between the picture of the
  building and the required materials, a spade (diggers) and a hammer (bricklayers) with **limit/total** (e.g. `4/6`: this site may use 4 of the 6
  diggers of the settlement) and arrows to change the limit. Below it, the number of workers that really work on the site is shown in brackets,
  e.g. `(3)`. The limit can never be higher than the number of workers that exist; the diggers are locked at 0 when the ground is flat (or the
  flattening is finished). If the limit is lowered, surplus workers leave the site and are used by other sites; when a site is finished, its workers are
  distributed to the other sites as before. Without any click nothing changes: the number of workers is chosen automatically as in the older versions.
  The spade is only shown for buildings that need the ground to be flattened.
- **Absolute numbers in the settlers settings** (patch 30): when the number of diggers or bricklayers is set to an **absolute** value, free settlers
  become diggers or bricklayers until that number is reached, even if no building asks for them at the moment, and the tool smithy makes the missing tools.
  The arrows change an absolute number by 1 (percentages still by 5 %). Switching from percent to an absolute number keeps the real number of workers
  (20 stay 20) instead of a number calculated from the percentage. With percentages the safety limit stays as before.
- **Settlers still to come** (patch 31): all residential buildings (small, medium, big; all nations) show the carrier icon and **Remaining: n**
  (Czech: *Zbývá: n*) under the picture of the building: how many settlers will still come out of the house. The line counts down to 0 and disappears.
  The **barracks** show **Free settlers: n** (Czech: *Volní osadníci: n*): how many settlers can still become soldiers (carriers reserved by the
  minimum carrier setting are not counted).
- **Find a building from the build menu** (patch 33): a right click (two-finger click) on a building button in the build menu selects the nearest building
  of that type (nearest to the middle of the screen) and centers the map on it. Another right click goes on to the next building of that type, so every
  one can be found. Nothing happens if you have no such building. This only changes your own view; it does not affect other players.

### Changed
- The key **Q** saves the game before it is left (patch 35). Before, a Q pressed by accident left the game at once and the game was lost. A second press of Q
  while it is saving leaves at once. The **Quit** button of the game menu still leaves without saving.
- Players who choose the same color and the same nation in a LAN lobby play together as one player (since 0.6.4-alpha); this is no longer marked as
  experimental.

### Fixed
- **Black terrain** (patch 29): sometimes the terrain was not drawn at all (black background, only buildings and units visible), mostly when the map is zoomed
  far out. The terrain is drawn line by line and a line outside of the map got a negative length, so OpenGL rejected the drawing of the whole terrain.
  Such lines are skipped now.
- **Thieves during the peace time** (patch 32): a thief can be made during the peace time, but it steals nothing (it only walks to the place it was sent to).
  When the peace time is over, it carries out its order at once, as the soldiers do (also for computer players).
- **Lobby preview** (patch 34): after the number of players in the lobby was lowered and raised again, the new slots stayed marked as unavailable, so a
  player was missing in the preview map (no circle with the number) and the start settings could be wrong. They are available again now.

## [0.6.4-alpha] - LAN lobby: colors, load game, chat, shared player

Same upstream base as before ([PR #92](https://github.com/paulwedeck/settlers-remake/pull/92), commit `47d1d4e`). New patches: `23-lobby-colors-and-positions.patch`,
`24-lan-load-game.patch`, `25-shared-player-experimental.patch`, `26-save-game-improvements.patch`, `27-ingame-chat.patch`,
`28-lobby-peace-time-and-layout.patch`. Changed patches: `18-smithy-output.patch`, `19-auto-work-area.patch`, `22-settler-messages-and-tool-demand.patch` (fixes, see below).

**Compatibility:** the network protocol of the lobby changed (colors, peace time), so **all players of a LAN game must use 0.6.4-alpha**.
Saved games of older versions can still be loaded; saved games made with 0.6.4-alpha (file format version 6, they contain the player colors)
cannot be loaded by older versions.

### Added
- **Player colors** (patch 23): the player list of the lobby (single player, LAN host and LAN client) has a new last column **Color**. The colors are
  sent over the network and used in the game. The preview map shows the numbers of the map slots (positions) at the real start points.
- **Load a saved game in LAN** (patch 24): new tab **Load game** next to **New match**. The host continues a saved game (single player and multiplayer
  saves are interchangeable). Position, nation and team are fixed by the save, the type (human/computer) can be changed. Every player needs the same
  save file; a player who does not have it gets a message that says where to copy it, instead of joining. The network clock counts its steps from the
  saved game time, so a loaded game stays in sync.
- **Shared player, experimental** (patch 25): in a LAN lobby, human players who choose the same color **and** the same nation play together as one player
  (shared position, shown with the same position number). It is a separate patch; remove it from `PATCH_NAMES` in the script if it causes trouble.
- **Better saving** (patch 26): the message "Game saved." (Czech: "Hra uložena.") is shown when a game is saved; the list of games shows the date **and
  time** of the save; the id of a saved game is the same on all computers of a LAN game (every computer saves when one player saves), so each player
  can load the save from his own folder; a saved game remembers the colors of the players and restores them (new saves only).
- **Chat in network games** (patch 27): press **Enter** (or click the chat button of the minimap) to write a message, **Enter** sends it, **Escape**
  cancels. The message is shown to all players, with the name and in the color of the sender. In single player games a short hint is shown.
- **Peace time shown to everybody** (patch 28): the peace time chosen by the host is shown to the other players in the lobby (they cannot change it).

### Changed
- The settings of the new-game window (number of players, start resources, peace time) are centered on the same line as their labels (patch 28).
- The format of saved games is now version 6 (patch 26, see compatibility above).

### Fixed
- The buttons of the requested and the offered materials of the laboratory of the Amazons (and of other buildings with four or five material
  buttons) overlapped; they are evenly spaced now (patch 18).
- The winegrower often found no work: vines grow only on slopes, so it now searches the whole range that is allowed for a work area (patch 19).
- Endless "no free settler" messages about a barracks or a building that was destroyed or conquered: requests of buildings that do not exist any more
  are dropped (patch 22).

## [0.6.3-alpha] - HD graphics, automatic work area, smithies, messages, growth

Same upstream base as before ([PR #92](https://github.com/paulwedeck/settlers-remake/pull/92), commit `47d1d4e`). New patches: `17-hd-graphics.patch`,
`18-smithy-output.patch`, `19-auto-work-area.patch`, `20-convert-specialists-to-bearers.patch`, `21-faster-growth.patch`,
`22-settler-messages-and-tool-demand.patch`. Changed patches: `08-in-game-messages.patch` and `12-language-selection-czech.patch` (new messages).

### Added
- **HD graphics** (patch 17): *Settings > HD graphics* (Yes/No, default No; restart needed). Units, buildings, objects, terrain and icons are enlarged 2x
  on the player's own computer from his own game files; the result is stored in `~/Library/Application Support/JSettlers/hd` and is never distributed.
  It uses the AI engine Real-ESRGAN ncnn Vulkan (MIT license) if it is part of the app, otherwise a built-in enlarger. The first start takes a few minutes.
- **Smithy output** (patch 18): the panels of the tool smithy and the weapon smithy show the finished products lying at the building (icon and count per
  kind, in extra rows of 5 icons when there are many).
- **Automatic work area** (patch 19): lumberjacks, stonecutters, fishers, waterworks, foresters, rice farms and beekeepers move their work area to the
  nearest work when there is nothing left to do (the lumberjack and stonecutter areas are bigger). Farms and winegrowers return to their default area, or
  move up to twice the work radius to the side of an obstacle or of a full field. Setting the work area by hand still works. The beekeeper's work area is
  twice as big as before.
- **Turn thieves and geologists back into carriers** (patch 20), like the pioneers; the converted units stay selected (also for pioneers); the long texts of
  the conversion buttons fit on the button.
- **New messages** (patches 08, 12, 22), in English and Czech: the tool for a building is missing; no free settler is available for a building; no free
  settler is available for arming soldiers in the barracks. The messages appear after 10 seconds and are repeated every 2 minutes while the problem lasts.
- **Tool smithy follows the settings** (patches 18, 22): it produces shovels and hammers up to the numbers of diggers and bricklayers set in the settlers
  settings, so it reacts whenever you raise these numbers during the game and the tools are missing in the storage (before, it worked only while a
  construction site was waiting). It does not produce tools that are already lying at the building or in a storage.

### Changed
- **Faster growth** (patch 21): corn grows 7 minutes (was 10), wine 6 (was 9), rice 7 (was 11), beehives 60-120 s when empty and 75-120 s while growing.
  Farmers, winegrowers, rice farmers and beekeepers pause 2 s instead of 8 s after every job. Ripe crops still rot after 3 minutes.
- **Barracks arm soldiers only from free settlers** (patch 22): carriers reserved by the minimum carrier setting stay carriers. Before, the barracks took
  them and the carriers were missing in the production.
- **Harvesting has priority** (patch 19): farmers, winegrowers, rice farmers and beekeepers harvest ripe crops also in former work areas and in the default
  area before they plant, so crops do not rot after the work area has been moved.
- The HD notice at the first start is shorter; the window is simply closed when the enlarging is done.

### Fixed
- Missing messages: a building that could not be occupied because of a missing tool or settler stayed silent (patches 08, 12, 22). Settlers reserved as
  carriers by the settings were counted as free, so no message appeared.
- False "cannot find work" messages of the workers (patch 19).
- A thief carrying nothing dropped one piece of wood when it was turned back into a carrier (patch 20).
- Typo in the header of the Czech translation file (patch 12).

## [0.6.2-alpha] - control groups, peace time

Same upstream base as before ([PR #92](https://github.com/paulwedeck/settlers-remake/pull/92), commit `47d1d4e`). New patches: `15-control-groups.patch`, `16-peacetime.patch`.

### Added
- **Control groups** (patch 15): select units and press **Control + 1 ... 9, 0** to store them in a group, press **1 ... 9, 0** to select that group
  again. Works for every unit type that can be selected (soldiers, thieves, pioneers, geologists, ...), so a group of geologists in a guarded mountain
  can be called back with one key. Details: only units are stored (not buildings); a selection with several types keeps the same rule as a manual
  selection (the type with the highest priority wins, e.g. soldiers before geologists); a unit is member of one group only (the last one it was
  added to, as in other strategy games); dead units are dropped from the group; Control + number with
  nothing selected empties the group; the groups are part of the user interface only (not saved with the game, not sent to other players).
- **Peace time** (patch 16): the "Peacetime" selection of the new-game screen (single player and the host of a multiplayer game) was a placeholder
  with only "without". It now offers 10, 20, 30, 40, 50 and 60 minutes. While the peace time runs, nobody attacks anybody (soldiers, towers and
  castles do not react to enemies); when it is over, the soldiers look around once more and fight as usual. The remaining time is shown at the top
  right, left of the zoom ("Peace time: 9:41", Czech: "Doba míru: 9:41"), and disappears when the peace time is over. The time is counted in game
  time (it stops while the game is paused and runs faster with a higher game speed). The host's setting is sent to all players as a normal game
  task, so it is the same for everybody and part of replays (players who join a multiplayer game see the selection greyed out; the countdown in the game shows the time). It is not stored in savegames (a loaded game starts without peace time). Texts are
  in English and Czech.

### Fixed
- **Marketplace shadow (Asian)** (patch 11): the two parts of the marketplace each carried the shadow of the whole building, so the shadow became a
  solid black area (the same problem as the Amazon storage). Only one part draws the shadow now.
- **Promote tooltip** (patch 06): once a soldier type has reached the highest level, hovering over the (invisible) promote button no longer shows
  "Promote ...".
- A modifier key (Control, Shift, Option, Command) pressed alone (patch 15) is no longer treated as a key event. It used to block the next key press until
  it was released, so no shortcut could be combined with a modifier key.
- **Keyboard focus** (patch 15): the game screen now takes the keyboard focus when the mouse enters it or is pressed on it. Before, nothing gave
  it the focus, so keyboard shortcuts could stay without any effect on the Mac.

## [0.6.1-alpha] - language selection, thieves, zoom indicator

Same upstream base as 0.6.0-alpha ([PR #92](https://github.com/paulwedeck/settlers-remake/pull/92), commit `47d1d4e`).
New patches: `12-language-selection-czech.patch`, `13-thief-fixes.patch`, `14-zoom-indicator.patch`.

### Fixed
- **Thieves never stole anything** (patch 13): a thief ordered to steal walked to the pile, started to take a good and aborted the action by itself after
  a moment to walk back home empty-handed, then repeated this forever. The "go home" order was set *before* the stealing instead of after it, and that
  order has a higher priority than the stealing. Now the thief takes one good, carries it back to its own ground, drops it there and waits for the next
  order. If the pile is empty when it arrives, it walks back. A thief ordered from enemy ground no longer takes that spot as its home.
- **Soldiers did not notice thieves** (patch 13): since patch 04 of 0.6.0 (soldiers only attack non-military units within 3 fields) swordsmen and
  pikemen noticed a thief only when it was 3 fields away. A thief standing on the ground of the soldier's team is now attacked from the full distance.
  (Archers still ignore thieves until another soldier has hit them - that is how the game was designed.)

### Added
- **Zoom indicator** (patch 14): the current zoom is shown at the top right of the game screen, left of the frame rate, version and time
  (e.g. `Zoom: 100%`, in Czech `Měřítko: 100%`). 100% is the original size. It makes it easy to get back to the normal view after zooming in or out.
- **Language selection** (patch 12): *Settings* in the main menu has a new **Language** list. The menus are rebuilt when the language is changed,
  so no restart is needed. Available: **English** (default) and **Czech**. The choice is saved in the game settings (setting `locale`).
  Switching back works completely: the score table after a game and the map filter buttons (e.g. *Imported*) are translated again as well
  (they used to keep the texts of the previous language).
- **Complete Czech translation** (`labels_cs.properties`, all 480+ texts): menus, buildings, materials, settlers, spells, messages, tooltips, dialogs.
  Texts that are missing in a translation fall back to English.
- **Czech characters in the in-game font**: the glyph atlas of the in-game text (messages, tooltips, panels) now contains
  the letters ě š č ř ž ý á í é ú ů ď ť ň and their capitals; before, they were not drawn.
- **Fixed a glyph texture bug** (patch 12): the quads of the characters in the last line of the glyph texture reached below the texture, so the bottom
  pixel row was stretched into a solid block under letters with a flat bottom (e.g. z, e, u). It was invisible before because those lines contained
  only rarely used characters.
- To add another language: add `labels_xx.properties` next to `labels_en.properties` and one entry in `GameLanguage.java`.

### Changed
- Documentation: the control hints are written for the Mac now (Control + two-finger click = forced move / recall, Option + two-finger click = patrol).
- **English is now always the default language.** Before, the language of the computer was used when a matching translation existed (de, es, pl, ...).
  Those translations are still in the game (incomplete, English fallback) but are not offered in the language list yet.
  An advanced user can still set `locale=de` (any language code) in the game settings file.
- English texts: fixed typos (e.g. "Summon Sto", "Irrigate dessert", "Musicvolume", "recruted soldiers", "Metalurgist"), added the missing texts of
  the settings (GUI scale, AI tower focus) and of the server editor (username). The settings entries "timerless redraw" and "system default" are
  translatable now.

## [0.6.0-alpha] - first public release

Based on [PR #92](https://github.com/paulwedeck/settlers-remake/pull/92) of upstream (Apple Silicon support), commit `47d1d4e`.
Every change below is a separate file in the [`patches`](patches) folder.

### Packaging and platform
- Native Apple Silicon (arm64) app in a DMG. The Java runtime is bundled, nothing has to be installed.
- OpenGL (JOGL) is the default graphics backend on macOS (the Vulkan/MoltenVK backend showed a gray game screen).
- The app works in `~/Library/Application Support/JSettlers` (the game writes logs and replays into its working directory,
  which is not writable when an app is started from Finder - "Start game" used to fail silently).
- The window title and the top right corner show the release version instead of the git commit.

### Fixed
- **LAN multiplayer** (patch 01): a game hosted on a Mac was not visible to other computers. The server announcement was sent to an IPv6 address first;
  on macOS this failed, the IPv4 announcement was never sent and the announcing stopped for good. It is now sent separately on every network interface
  and one failing destination no longer stops the others.
- **End-of-game statistics** (02): all players were shown as `HUMAN`. AI players now show their real type (e.g. `AI_VERY_HARD`), human players their name
  (game setting "player name", default: the Mac user name).
- **Spell "Gifts of the gods"** (03): mana was spent but often nothing appeared (0 stacks were possible, stacks could be empty and about a third of the
  possible goods cannot be dropped). Now 1-5 stacks of 1-8 droppable goods (no gold, no gems) appear on free own or neutral ground.
- **Soldiers chasing passers-by** (04): soldiers ran across the map after every enemy unit within 30 fields, including geologists, so one AI geologist could
  lure a whole army away and orders could not be followed. Non-military enemy units (geologists, pioneers, thieves, carriers) are now only attacked
  within 3 fields. Military units and priests are still engaged from the full distance.
  (`Ctrl` + right click = forced move that ignores enemies, `Alt` + right click = patrol; on a Mac: Control + two-finger click.)
- **Text quality and size** (05): all texts are 50 % bigger (setting `font-scale`) and have no colored (cyan) fringe any more. The glyph texture was
  uploaded with swapped color channels (ARGB instead of RGBA). Every font size now has its own glyph texture rendered directly in its final pixel size
  (before, one 30 px texture was scaled down to 11-17 px and looked jagged). On macOS "Helvetica Neue" is preferred (fallback Arial).
- **Game speed and frame rate limit** (10): the game ran about 10 % slower than the set speed (`Speed 0.9` at 1.0x) because the game clock waited a fixed
  50 ms after every step. It now follows the real time. A frame rate limit of 60 only reached about 52 FPS because of a coarse timer; frames are now paced
  with nanosecond precision.
- **Amazon storage building: black artifact** (11): the building consists of 6 sprite parts and each part carries the shadow of the whole building.
  The translucent shadow (53 % opacity) was drawn six times on top of itself and came out solid black. It is now drawn once.
  (The game data is fine; the same artifact is present in the unmodified Android version.)
- **In-game messages** (08, 09): the texts overlapped the left side panel. They are now placed right of the panel
  (setting `message-offset-x`, default 50 px). Messages of rice farms and beekeepers showed their raw key (`Cannot_find_work_rice_farm`); they have proper
  texts now, and any other message without a translation shows a readable text instead of the raw key.

### Added
- **Click on a message jumps to its place** (08), e.g. to the woodcutter that cannot find trees. Messages are colored by kind
  (attacks red, "no work found" orange, minerals green).
- **"No soldier available" message** (08): a tower, large tower or castle that has waited 5 seconds for its first soldier (nobody in reach, so its border
  does not expand) reports it; repeated every 2 minutes while it is still empty.
- **Building costs in the build menu** (06): hovering over a building shows the materials needed (e.g. `Plank: 2, Stone: 3`).
- **Tooltips next to the mouse cursor** (07) instead of under its tip (settings `tooltip-offset-x` / `tooltip-offset-y`).
- **Settings file** `~/Library/Application Support/JSettlers/tweaks.properties` (created at the first start, commented) with `font-scale`, `tooltip-offset-x`,
  `tooltip-offset-y`, `message-offset-x` and `jvm-options`. The file used is recorded in `tweaks-status.txt` next to it.

### Known issues
- With the OpenGL (JOGL) backend the frame rate is limited to roughly 90 FPS and drops by about 10 FPS when zoomed out or in big battles: every frame is
  read back from the graphics card and copied into the window by Java (`GLJPanel`). The setting `jvm-options=-Dsun.java2d.metal=true` in `tweaks.properties`
  can be tried (not tested).
- The app is signed ad hoc and not notarized by Apple, so macOS asks for a confirmation at the first start (see the README).
- Only Apple Silicon Macs are supported by this build. Not tested with macOS versions other than macOS 27.
- Not all message texts are translated into all languages; missing ones are shown in English.
