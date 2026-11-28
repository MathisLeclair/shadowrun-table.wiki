# Combat

Shadowrun Table runs SR5 combat end to end: the GM pulls enemies from a ready-made **Bestiary** (*Bestiaire*) or generates them on the spot, drops them on the map, and starts the **Initiative** (*Initiative*) tracker in the right-hand dock. Attacks are targeted on the map and resolved step by step in an attack tray: the attacker rolls, the defender defends, the target soaks, and the damage lands on the condition monitor by itself. Grenades scatter and blast, gas clouds poison, and characters with Demolitions can build and set off real explosive charges. The rules are the SR5 core rulebook's (with Run & Gun for special actions and demolitions); where a rule needs judgement, the app suggests and the GM decides.

## Bestiary and spawning enemies

![The Bestiary: templates by folder, with their Professional Rating and initiative](images/bestiary.png)
*The Bestiary: templates by folder, with their Professional Rating and initiative.*

**For the GM.** The **Bestiary** tab holds about 60 NPC templates sorted into folders: the Project Lazarus cast, gangs, corporate security, specialists, critters, IC and spiders, plus the villains of the later acts (the exact list depends on the table's content pack). Pick a template to see its stat block, then:

- **Spawn** (*Faire apparaître*): choose the map, the **Count** and the **Visibility** (**Visible** or **Hidden** (*Caché*)). NPCs appear next to the token you have selected on the map, or in the middle of the map. Each copy is a full NPC with its own sheet, numbered (« Ganger 2 »), marked hostile. Pick **— None (sheets only) —** to create sheets without tokens.
- **+ Combat** adds the spawned NPCs straight to the initiative.
- **+ New template**, **Edit**, **Duplicate** and **Delete** manage templates; folders can be renamed. **Import** / **Export** move templates as JSON files.
- An NPC already in play can be saved back as a new template.
- The **In play** list shows every NPC spawned from a template.

Grunts follow the SR5 grunt rules: one condition monitor and no Edge.

## Enemy generator

![The enemy generator: archetype, Professional Rating, options and a live preview](images/enemy-generator.png)
*The enemy generator: archetype, Professional Rating, options and a live preview.*

**For the GM.** **Create an enemy** (*Créer un ennemi*), in the Bestiary, builds NPCs from an archetype (metahumans or critters) and a **Professional Rating** (*Indice de professionnalisme*) from 0 to 6, following the SR5 NPC rules.

- Choose the archetype, rating, metatype (or random) and whether it is a **Grunt group**; add an optional **Lieutenant** (PR +1, with Edge) on top of the group.
- **Preview** shows the stat block first; **New roll** gives another take on the same archetype and rating. The same choices always give the same NPC.
- **Add to bestiary** saves the template in the « Generated » (*Générés*) folder; **Spawn on the map** places the NPCs (visible or hidden) and can add them to the combat at once.

## Initiative tracker

![A fight in progress: the initiative tracker in the dock, the acting runner highlighted on the map](images/combat-gm-map-initiative.png)
*A fight in progress: the initiative tracker in the dock, the acting runner highlighted on the map.*

The **Initiative** tab of the right dock is the combat tracker. Everyone sees it; players see only the participants they are allowed to see.

**For the GM.**
- **New combat** starts a fight on the active map with the tokens already there; **+ Selection** adds the tokens selected on the map.
- **Roll the NPCs** rolls every NPC's initiative; **Roll all** also rolls for players who have not rolled. **Start** begins the combat.
- **Next turn** moves to the next participant; **New turn** starts a new Combat Turn (everyone rerolls); a button undoes the last turn change. **End the combat** closes it.
- Hidden NPCs stay invisible to players until you **Reveal** them. NPCs whose token is out of a player's sight are not listed for that player either.
- Click a score to edit it; mark a participant **Out** (*Sorti*) or remove them.
- Quick damage buttons (**+1P**, **+1S**) and a custom damage / healing field (« 5P », « 3S », « -2P » to heal).

**For players.**
- **Roll your initiative** (*Lance ton initiative*) when the GM opens a fight. A decker can choose the **Initiative type** (physical, cold sim or hot sim Matrix initiative).
- **Blitz (1 Edge)** rolls 5D6 this turn; **Seize the Initiative** (1 Edge) acts first this turn.
- **Delay** holds your action; **Act now** takes it later in the pass.
- « It's your turn! » shows when you are up; **End my turn** passes the hand.

**What is automated.**
- Initiative Passes (SR5 p. 159): each pass subtracts 10, and anyone still above 0 acts again. Wound modifiers lower the initiative score.
- Matrix participants have their own entries: a host's IC (Host Rating × 2 + 4D6) and a decker's agent (Data Processing + Rating + 4D6), run from the Matrix tab. Drones on autopilot get their own entry too (see [[Vehicles and Drones]]).
- **Action counter** (SR5 p. 163-167): each Initiative Pass allows 1 Free Action plus 2 Simple or 1 Complex Action, and one attack. Attacks, reloads and Matrix actions are counted by themselves (a single shot is Simple, a long burst or full-auto Complex, a melee attack Complex); **+ Action…** counts anything else, and a click on a counted action takes it back. Going over budget is flagged, never refused: the GM can allow it. **End my turn** glows once every Simple and Complex Action is used.
- Interrupt actions such as dodge (−5) or full defense (−10) cost initiative instead.
- Movement on the map is limited to the run rate (AGI × 4 m per Combat Turn, SR5 p. 161) for players' tokens.

## Targeted attacks

**Picking a target.** Players click another token on the map; anyone can also use the token menu **Target** (*Cibler*). For a grenade, use the cell menu **Aim at this point (grenade)** (*Viser ce point (grenade)*). A banner then offers **Attack** (*Attaquer*), which opens the roll dialog with **Action**, **Target** and **Ammunition** fields. You can also attack by clicking a weapon on your sheet.

**What the app handles.**
- **Firing modes and rounds** (SR5 p. 179-180): single shot, semi-auto, semi-auto burst, burst fire, long burst, full auto (Simple or Complex) and suppressive fire, with the right number of rounds spent. A weapon short of rounds fires what is left, with a smaller defense penalty.
- **Range** (SR5 p. 185): measured between the two tokens, shown as a modifier line (« medium range (18 m) −1 »). The map ruler uses the same bands.
- **Environment** (SR5 p. 175): visibility and wind from the map's weather, light at the target's cell, smoke clouds and flash-pak glare, combined as in the book. Low-light, thermographic and ultrasound vision, flare compensation and smartlinks compensate.
- **Cover read from the map** (SR5 p. 189-190): the app traces lines of sight from the shooter to the target and suggests partial (+2) or good (+4) cover. Cover only counts after the defender takes the **Take cover** (*Se mettre à couvert*) Simple Action, which marks the token « in cover » until it moves. A prone target at 20 m or more counts as in good cover anyway. With no line of sight at all, the shot is **blind fire** (−6).
- **Special actions** (*Actions spéciales*): anyone can make a **Called Shot** (−4 dice, +2 DV, SR5 p. 195) or a shortened burst such as Double Tap or Aimed Burst. Martial arts techniques and qualities from Run & Gun (Haymaker, Full Offense, Agile Defender…) unlock more; the sheet's Combat tab lists them with **Use**. Edge and initiative costs are paid after the roll.
- **Grenade launchers**: you choose which minigrenade you fire.
- Ammunition, reloads (Simple or Complex depending on the magazine) and spare magazines are tracked on the sheet (see [[Gear and Inventory]]).

## Defense and soak

The attack tray (**Attacks**, *Attaques*) walks each attack through its steps, with prompts for the people involved.

1. **Defense** — the target's player (the GM for NPCs) clicks **Defend** (*Se défendre*): REA + INT (SR5 p. 188), with an active defense to pick (dodge, parry, block, full defense, or an unlocked R&G option) and situation chips: cover, running, prone, in melee, in a vehicle. The app adds the fire mode, area attack, reach and the −1 per defense already made this turn. Dodge works against ranged attacks too (SR5 p. 191). No net hits for the attacker means a miss; a tie with cover ticked « hits the cover ».
2. **Soak** — **Resist damage** (*Encaisser*): BOD + armor modified by AP against the DV plus the attacker's net hits (SR5 p. 173). Damage is Stun when the DV is below the modified armor. **Push the Limit** with Edge is offered.
3. The damage goes on the condition monitor; Stun overflow rolls into Physical (SR5 p. 169).

**For the GM.** **Auto** rolls defense then soak with no options (cover ticked when the target took cover); **Resolve by hand** lets you set the outcome; **Clean up** clears resolved attacks and blasts from the map. The attacker or the GM can cancel an attack.

Combat spells and spirits' natural attacks (elements, Energy Aura) go through the same tray: see [[Magic]].

## Grenades, blasts and gas

- **Scatter** (SR5 p. 182): 3 hits land on the point; otherwise 2D6 sets the direction and a few D6 minus hits the distance (more for launchers, missiles and rockets). A glitch doubles it; a critical glitch drops it at the thrower's feet.
- **Blast** (SR5 p. 435): every token with a sheet within reach gets its own soak, with the DV reduced by distance. The blast is drawn on the map with its DV rings until the end of the Combat Turn (one minute out of combat).
- **Smoke, thermal smoke, gas and flash-paks** leave a cloud until the end of the fight (10 minutes out of combat), which affects visibility and light for attacks through it.
- **Gas and toxins** (SR5 p. 409-410): no blast damage; each token in the cloud rolls **Resist the gas** (BOD + WIL). A chemical seal, or a gas mask against an inhalation toxin, protects completely. Narcoject and Gamma-Scopolamine come from syringes and patches, not grenades.

## Afflictions

A toxin can leave an affliction, listed on the sheet's Combat tab with its duration (the GM can remove it):

- **Disoriented**: −2 dice on every test except resistance tests.
- **Nauseous**: wound modifiers doubled.
- **Paralyzed** (SR5 p. 409): −2 dice; when the toxin overwhelms the character's Reaction, no physical action at all (shown on the sheet, enforced by the GM).
- **Incapacitated**: shown only; the GM applies it.

An antidote patch adds its Rating to Toxin Resistance Tests for 20 minutes (SR5 p. 451). Afflictions and blasts expire by themselves at the end of their duration.

## Map marks

During a fight the map shows a reticle on the target, the aimed point with a preview ring of the blast, arrows from attackers to targets, blasts with their DV rings, smoke and gas clouds, and placed explosive charges (a small blinking square, visible to the owner and the GM). Players see only the marks on the map being shown and never learn the name of a hidden attacker.

## Explosives and demolitions

Characters with Demolitions, explosives in their inventory, or charges in progress (and the GM) get an **Explosive charges** (*Charges explosives*) section on the sheet's **Gear** tab. The rules come from Run & Gun « Advanced Demolitions » (p. 175-191).

1. **New charge** (*Nouvelle charge*): take an explosive from the inventory (or a free one), set kilos, number of devices, detonator, anti-removal modifications, complexity and tamping. A preview shows the DV (rating × √kg, R&G p. 176) and the build threshold.
2. **Shape (Demolitions + LOG)**: once per charge, each hit makes the charge more powerful (+1 rating) or more precise (−1, for breaching). A shaped charge is directional.
3. **Build (Extended Test)** (*Fabriquer (test étendu)*): Demolitions + Logic until the threshold is reached (R&G p. 178). A glitch makes a dud; a critical glitch blows up in the builder's hands.
4. **Place…** (*Poser…*): on the ground, on a barrier (breach or cut through a given material and thickness), in or on a vehicle (car bomb, under a seat, or an axle charge to disable it), or on a building. The dialog shows the numbers the server will use.
5. **Detonate** (*Faire exploser*): every token caught soaks the blast; barriers open holes, buildings may collapse, vehicles may be destroyed, and a car bomb's fuel adds to the blast. Explosive damage is always Physical.

**Homemade explosives**: the player sees the rating they believe in; the GM sees and sets the real one (it may be weaker, or not explode at all) and can mark duds. A drone can plant a charge (−3 dice). Big blasts can leave a background count, logged for the GM.

**Not automated**: buying homemade explosives, timers and triggers (someone presses **Detonate** when it goes off), radio noise, the 60° arc of a directional blast on the map, and fires after the blast.

## A combat turn

1. The GM spawns enemies from the Bestiary (hidden or visible) and clicks **New combat** in the Initiative dock.
2. Players **Roll your initiative**; the GM clicks **Roll the NPCs**, then **Start**.
3. On your turn, target a token, click **Attack**, pick the action and firing mode, and roll. Take cover or count other actions with **+ Action…**.
4. The target clicks **Defend** in the attack tray (the GM uses **Auto** for NPCs), then **Resist damage** if hit. Damage is applied by itself.
5. Click **End my turn**. When everyone has acted, the next Initiative Pass begins at −10.
6. After the last pass, the GM clicks **New turn**: everyone rerolls. **End the combat** when it is over.

## See also

- [[Character Sheets and Dice]]
- [[Gear and Inventory]]
- [[Vehicles and Drones]]
- [[Magic]]
- [[The Matrix]]
- [[Maps and Vision]]
