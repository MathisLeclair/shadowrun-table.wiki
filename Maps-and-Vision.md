# Maps and Vision

The **Map** (*Carte*) tab is the live battle map everyone shares. The GM decides which map the players see; each player sees it through their own character's eyes, with fog of war, line of sight, lights and closed doors all taken into account. The GM builds and organises maps in the **Maps** (*Cartes*) tab: hand-drawn tile maps, illustrated maps with an image background, scenes imported from Foundry VTT, or copies of maps from the server's shared library.

## The live map

![The GM sees the whole map: lights, NPCs, the cameras' field (GM-only area)](images/map-gm-view.png)
*The GM sees the whole map: lights, NPCs, the cameras' field (GM-only area).*

### For the GM

The toolbar at the top of the map (it can be collapsed) holds the table-wide switches:

- **Show to players** (*Montrer aux joueurs*): makes the current map the one players see. Players only ever receive that one map, never the others.
- **Fog** (*Brouillard*): fog of war for players. Turned off, players see the whole map.
- **Lock** (*Verrou*): blocks all player movement, for a cutscene or a pause.
- **Place PCs** (*Placer les PJ*): puts a token on the map for every PC that is missing.
- **Ambient lighting** (*Éclairage ambiant*), and the weather: **Visibility** (light / moderate / heavy rain or fog) and **Wind**. Both feed the environmental modifier of ranged attacks.
- **Preview what players see** (*Prévisualiser ce que voient les joueurs*): switch between **GM view**, **Party view** (*Vue du groupe*) or one PC's point of view to check what is revealed. **Unseen areas** (*Zones non vues*) tints the cells no PC can see.
- **Show walls** (*Afficher les murs*): draws the segment walls of an illustrated map over the image (only you see them).
- **Bestiary** (*Bestiaire*): a drawer to search NPC templates and drag them onto the map (or click one, then click a cell). Options include **Place hidden** (*Placer caché*) and **Add to combat** (*Ajouter au combat*).

Right-click a token or a cell for its menu: open the sheet, centre on it, show or hide it from players (**Hide from players** / *Cacher aux joueurs*), set statuses, turn a flashlight on or off, remove it, place a PC or an NPC, add a light or a GM note, ping, and **Show on the table displays** (see [[Interface and Table Displays]]). Several tokens can be selected and handled at once.

Hidden tokens, GM notes, GM-only areas and the map description never reach the players.

### For players

- Drag your own token to move it. The path and its length in metres are shown; you can only move to cells you can reach without crossing walls or closed doors.
- Click another token to target it, click a nearby door to open or close it, double-click your token to open your sheet.
- **Alt+click** or a **long press** pings a spot for everyone ("look here").
- Right-click your token to switch on a flashlight (6 m), mark yourself prone or in cover, or **Sneak** (see below).
- If the GM has locked movement, the map says so.

In combat, the distance you can move per Combat Turn is limited by your run rate (SR5 p. 161). The movement budget left is shown as you drag.

### Ruler and cover

- The **ruler** (📏 button or the `M` key, `Esc` to leave) measures a straight-line distance in metres. Nobody else sees it.
- Started from one of your own tokens, it also lists your ready ranged weapons with their range band at that distance ("medium range −1", "too close", "out of range").
- When you have a target, a line is drawn from attacker to target: green for clear, amber for partial cover, orange for good cover, dashed grey for no line of sight. The cells that block are tinted and the target banner names the cover. Attacks use this cover. Attacks themselves are covered in [[Combat]].
- Gear zones such as jammers and white noise generators are drawn as rings around the carrier's token and move with it.

## Vision and fog of war

![The same map from a player's side: only what the runners can see is revealed](images/map-player-fog.png)
*The same map from a player's side: only what the runners can see is revealed.*

Each player sees what their characters can see from their token's cell:

- Walls, closed doors, pillars, machinery and dense trees block sight. Windows, counters, furniture and crates block movement but not sight.
- **Bright** light: everything in line of sight is visible. **Dim** light: visible within 12 cells (24 with low-light vision). **Dark**: only cells lit by a map light or a token's light (radius doubled with low-light vision), or within thermographic range (10 cells).
- A character's senses come from the token, else the character: metatype (elves and orks have low-light vision, dwarves and trolls thermographic, SR5 p. 66), qualities, cyberware and powers.
- Tokens have no facing: vision is all-around.
- Explored cells stay remembered under the fog. The GM can enable **Shared party vision** (*Vision partagée du groupe*) so the party sees what any PC sees, and reset the fog memory in the editor.
- Astral forms only show to players whose characters can perceive astrally (see [[Magic]]).
- Secret doors look like plain walls to players until they are opened.

## Doors and locks

Doors can be regular doors, gates, shutters or secret doors, each open, closed or locked.

- Players can open or close an unlocked door when one of their tokens stands next to it. Only the GM opens a locked door without a lock defined.
- The GM can give a door a lock: key lock, keypad, cardreader or biometric, with a rating (1-6) and an optional anti-tamper rating (1-4).
- Right-click a locked door and pick **Bypass the lock…** (*Contourner la serrure…*). The dialog shows which of your characters are in reach, the lock kind and the available steps, with the reason a step is unavailable ("Needs a lockpick set or an autopicker", "Open the case first"). Choose the gear, a modifier, **Push the Limit (Edge)** and the wireless switch.
- What is automated (SR5 p. 359-360, tools p. 447-448): picking a key lock, opening a maglock case, the anti-tamper test (a failure trips the alarm), rewiring, sequencers, maglock passkeys and forged keycards (opposed by the maglock). These are extended tests (SR5 p. 48). Out of combat the whole test is rolled at once and you get the number of Combat Turns it took. In combat it is one roll per Complex Action and the hits add up.
- Players see the lock kind but not its rating, anti-tamper or alarm. The GM can reset a tripped alarm and lock the door again.
- **Not automated**: biometric (print and voice) scanners are left to the GM.

## Sneaking past guards

A player right-clicks their token and picks **Sneak** (*Se faufiler*). The app rolls Sneaking + Agility [Physical] with the character's own modifiers (Catlike, chameleon suit and so on) and shows "Sneaking: N hits · waiting for the GM".

The GM gets a prompt listing every NPC token that could notice: distance, whether it **sees** the sneaker (line of sight and light) or is out of sight (hearing only), and the visibility and light modifier. The GM ticks observers, adds Perception modifiers (distracted, actively looking, far away, stands out, interfering sound…, SR5 p. 135), can choose **Teamwork** (*Travail d'équipe*) for several observers (SR5 p. 49) and **use Sneaking** instead of Perception (SR5 p. 136), then clicks **Roll Perception** (*Lancer la Perception*). Observer rolls are secret. An observer needs more hits than the sneaker; a tie goes to the sneaker.

The GM then decides **Hidden** (*Caché*) or **Spotted** (*Repéré*). A hidden token gets the "hidden" status. **Left to the GM**: the final outcome, noise (there is no separate noise table), and asking for a new check when the situation changes. Moving does not clear the status.

## Building maps

![The map editor: tools and tiles on the left, map settings on the right](images/map-editor.png)
*The map editor: tools and tiles on the left, map settings on the right.*

The **Maps** tab (GM only) lists the table's maps by folder (e.g. "Act 1"), with search, **+ New map**, duplicate, export and import, delete, and **Show** to display one to players.

A new map can start empty, as an interior (floor surrounded by walls), an exterior, an illustrated map (image plus segment walls) or a copy of a library map. A map's **Matrix host…** button creates the security host of that map, whose cameras, lights and doors become Matrix devices (see [[The Matrix]]). The editor has:

- **Tiles** (*Tuiles*): paint floor, walls, doors, windows, counters, furniture, crates, pillars, machinery, vehicles, stairs, water, vegetation, rubble, hazards and more. Each tile type blocks movement, sight, both or neither.
- **Draw walls** (*Tracer des murs*): thin segment walls, windows and doors drawn over an image.
- **Background image** (*Image de fond*): **Import an image…**, with opacity, either as the floor itself or as an underlay under tiles.
- **Lights** (radius and colour, on or off), **Doors**, labelled **Areas** (rooms, optionally GM-only) and **GM notes**.
- **Tokens**: linked to a character sheet or a free token without a sheet, with disposition, statuses, low-light, thermographic and darkvision range.
- Map size, metres per cell, theme, lighting, folder and a GM description. **Reset the fog**, undo/redo (Ctrl+Z / Ctrl+Y). Changes are saved automatically.

Players can also turn on **Detailed scenery** (*Décor détaillé*) for textured floors and drawn furniture in their own browser.

## Foundry scenes and the shared map library

![The Maps tab: the table's maps, the one shown to players, the library](images/maps-list.png)
*The Maps tab: the table's maps, the one shown to players, the library.*

- **Foundry scenes** imported from a Foundry VTT world become maps that keep their artwork, walls, doors and lights. See [[Chummer and Foundry Import]].
- The **map library** is shared by every table on the server: battle maps (for example Fragmaps you own) with their walls, doors, lights and areas already traced. In **Maps → Library** (*Bibliothèque*) the GM can search by name, place or mood, filter, open a **Preview** with the walls shown, and **Add to this table** (*Ajouter à cette table*).
- Each table works on its own copy: tokens, fog, door states and your edits never leak to other tables.
- When the library has a newer version, the map card shows a badge. **Library…** compares your copy with it, then **Update from the library** (tokens, notes, fog and door states are kept), **Publish my fixes to the library**, or **Detach** the map.
- Only library maps can be published, never custom maps (they may contain spoilers). Tokens, notes, fog and GM-only areas are never published. The server admin can reserve publishing to themselves and manages the library in `/admin` (see [[Hosting and Administration]]).
- Map images are the owner's content and are not shipped with the app: they have to be on the server.

## See also

- [[Combat]]
- [[Magic]]
- [[The Matrix]]
- [[Interface and Table Displays]]
- [[Chummer and Foundry Import]]
- [[Hosting and Administration]]
