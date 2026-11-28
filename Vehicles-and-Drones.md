# Vehicles and Drones

Cars, bikes, boats, aircraft and drones live on their owner's character sheet, on the **Gear** (*Équipement*) tab, one card per vehicle. From that card a runner chooses who is at the controls and how (manual, remote, jumped in, autopilot), rolls Vehicle Tests, fires mounted weapons, puts the vehicle on the map and rams things with it. The GM can run full SR5 Chase Combat from the **Initiative** dock. Rigger tools from Rigger 5.0 are there too: target locks, electronic warfare, swarms, repairs and rigger qualities. The rules follow the SR5 core rulebook (p. 199-205, 265-270).

## The vehicle card

Each card shows, on the left, the vehicle's state and, on the right, its controls, tests and weapons.

- **Stats** (Handling, Speed, Acceleration, Body, Armor, Pilot, Sensor, Seats), including installed modifications. Handling and Speed shown as « 4/3 » are on-road / off-road; the **Off-road** (*Tout-terrain*) switch picks the second value.
- **Condition monitor** (SR5 p. 199): 12 + half Body for vehicles, 6 + half Body for drones. Click a box to set damage. Every 3 boxes lower the vehicle's Handling by 1 (not the driver's dice, SR5 p. 201). Vehicles ignore Stun damage, except electrical damage. A full monitor means destroyed.
- **Breakdowns** from called shots (flat tires, broken axle, jammed doors…) are listed until repaired.

**Who can act for a vehicle:** the GM, the owner's player, and the player of whoever is at the controls.

## Control modes

On the card, choose **At the controls** (*Aux commandes*) and the mode:

- **Manual** (*Manuel*): a character drives with the physical controls; an AR interface gives +1 to the limits.
- **Remote control** (*Télécommande*): through a commlink, deck or RCC; AR +1 or VR +2 to the limits, never above the controlling device's Data Processing.
- **Jumped in** (*Immergé*): needs a control rig and a rigger interface (drones have one). VR +2 and the control rig rating to the limits, the rig rating off thresholds, +1 die in hot sim (SR5 p. 266).
- **Autopilot** (*Pilote automatique*): the vehicle's Pilot program acts with its autosofts. Needs a Pilot rating.

Players can only put their own runners at the controls; the GM can put anyone. Switching to or from autopilot during a fight adds or removes the vehicle's own initiative entry.

## Vehicle Tests

**Vehicle Test** (*Test de véhicule*), SR5 p. 199-201:
- Pool: Vehicle skill + Reaction (the skill is guessed from the vehicle, the GM can override it), with the driver's sheet modifiers and wounds. On autopilot: Pilot + Maneuvering autosoft.
- Limit: Handling, or Speed in a Speed environment, adjusted by the control mode.
- Threshold: from Easy (1) to Extreme (4+), plus the terrain (open 0, light +1, restricted +2, tight +4).
- The dialog previews the pool, limit and threshold before you roll, and the result says whether you made it. A Vehicle Test counts as a Complex Action and regains control of an out-of-control vehicle.

Other tests on the card:
- **Perception** through the vehicle's sensors: Perception + INT [Sensor] (autopilot: Pilot + Clearsight).
- **Stealth**: Sneaking + REA [Handling], the Sneaking dice capped by the driver's vehicle skill (SR5 p. 184).
- **Pilot program**: Pilot × 2 when something unexpected happens (SR5 p. 269), threshold set by the GM.

## Mounted weapons

- **+ Mount a weapon…** (*+ Monter une arme…*) puts a ranged weapon from the owner's sheet on the vehicle; **Take it off the vehicle** dismounts it.
- **Fire** (*Feu*) shoots from the vehicle's token with Gunnery (SR5 p. 183-184): manual Gunnery + AGI [Accuracy]; remote or jumped in Gunnery + LOG [Accuracy]. Firing a mounted weapon is a Complex Action in any fire mode.
- Passive targeting uses Gunnery + LOG [Sensor].
- A drone on autopilot fires with Pilot + its Targeting autosoft for that weapon; without one it cannot fire.
- When someone remote-controls or rigs a vehicle, only they fire its weapons. On manual control, a passenger can man a mount while someone else drives.

## Vehicle tokens and movement

- **Put on the map** (*Placer sur la carte*) places the vehicle next to its driver's token on the shown map; **Remove from the map** takes it off. Drones take one cell, vehicles two, very large vehicles (Body 16+) three.
- A vehicle token shows the vehicle's damage bar (amber) instead of a character's tracks, and a « destroyed » marker when wrecked.
- Vehicle tokens move by the SR5 Movement Rates Table (p. 202), walking or running by Speed.

## Attacks against vehicles

Targeting a vehicle token attacks the vehicle, not its passengers (SR5 p. 205). The attack tray switches to vehicle rules:

- **Defense**: the driver's REA + INT. **Evasive driving** (*Conduite évasive*) adds INT for −10 initiative (not against a ram). A drone on autopilot or remote control defends with Pilot + Maneuvering [Handling].
- **Soak**: Body + Armor modified by AP. A DV below the modified Armor does nothing.
- Grenade and explosive blasts hit vehicle tokens in reach; gas does not.
- **Biofeedback**: a jumped-in rigger takes half the boxes as biofeedback, plus dumpshock if the vehicle is destroyed under them, resisted with WIL + Firewall (Physical in hot sim, Stun in cold sim).
- **Called shots at vehicles** (Run & Gun p. 115; tires SR5 p. 205): engine block, fuel tank or battery, axle, antenna (a remote-controlled vehicle falls back to its autopilot), door lock, window motor, tires (−2 dice per flat tire on Vehicle Tests). Effects stay on the vehicle until repaired; a disabled vehicle cannot make Vehicle Tests, chase actions or rams.

## Ramming and crashes

- **Ram** (*Éperonner*) needs a target picked on the map. It is a melee attack with Vehicle skill + REA [Handling] (−3 at running rate), SR5 p. 203. Pedestrians can only dodge or fully defend; a driven vehicle defends with REA + INT [Handling].
- The DV comes from the Ramming Damage Table by speed (Body ÷ 2 up to Body × 10), AP −6 against characters. When it hits, the rammer's vehicle soaks half the DV. Both drivers then owe a Vehicle Test.
- **Crash** (GM, SR5 p. 201-202): the vehicle and the chosen passengers resist DV = Body, AP −6. A Composure (4) test for everyone aboard is logged for the GM to apply.

## Chase combat

**For the GM.** In the **Initiative** dock, **Start a chase** (*Lancer une poursuite*): pick the vehicles, their role (pursuer or quarry) and range, the environment (Speed or Handling) and the terrain. Each Combat Turn you can change the environment and terrain, move to the **Next turn**, and flag vehicles as lost, out of control, crashed or hidden. Players do not see hidden vehicles.

**For drivers.** Chase actions (SR5 p. 203-205):
- **Catch-up** (*Rattraper*) / **Break away** (*Semer*), any range: each hit over the threshold moves one range band, at most the vehicle's Acceleration. Past Extreme, the pursuer must keep the quarry in sight or lose it.
- **Cut-off** (*Couper la route*), Short range: opposed test; the target must pass a Vehicle Test or crash.
- **Ram** (*Éperonner*), Short range: opposed test; the target takes the rammer's Body + net hits, the rammer half its Body.
- **Stunt** (*Cascade*), quarry only: threshold set by the GM; failure means out of control, success forces every pursuer into the same test or falls them back a range.

Ranges are Short, Medium, Long and Extreme, wider in a Speed environment. An out-of-control vehicle gives −2 to everything done aboard until a Vehicle Test regains control. The opposing side of a chase test is rolled at once so actions resolve fast. Tests the chase hands you (following a stunt, keeping the quarry in sight) show up in the panel to roll.

**Left to the GM**: the −2 for passengers firing non-mounted weapons out of the vehicle, and what happens after a failed stunt (crash or the pursuers gain a range).

## Drones and rigging

- **Drones in initiative**: a vehicle on autopilot placed on the combat map has its own entry (Pilot × 2 + 4D6). A driven, rigged or remote-controlled vehicle acts on its driver's initiative.
- **Autosofts** (Maneuvering, Targeting, Clearsight, Evasion, Stealth, Electronic Warfare) are set on the vehicle by the GM. Sharing autosofts from an RCC is not modelled: give the drone the autosoft.
- **Swarms** (Rigger 5.0 p. 31): drones of one owner with the same swarm name act as one drone, with bonus dice and limits per extra drone and a single initiative entry. Each drone is still targeted and damaged on its own.
- **Target locks** (SR5 p. 184, Rigger 5.0 p. 30): **Lock** (*Verrou*) makes a Sensor Test against a token; the net hits lower its defense against that vehicle's weapons. Locks are secret.
- **Electronic warfare** (*Guerre électronique*, Rigger 5.0 p. 30): Break Target Lock, Confuse Pilot, Detect Target Lock (the answer is whispered to you), Suppress Noise, Target Device (bonus dice for your vehicles against a token this Combat Turn), with your RCC's Noise Reduction.
- **Repair** (Rigger 5.0 p. 29-30): an Extended Mechanic + LOG test with working conditions, tools and missing parts; it reports the hours taken and the parts cost (logged, not charged). A totaled vehicle cannot be repaired.
- **Rigger qualities** (Rigger 5.0 p. 33-34): Chaser, Stunt Driver, Speed Demon, Too Much Data, Subtle Pilot, Accident Prone and Grease Monkey apply their modifiers. Motion Sickness, operational time and takeoff / landing distances stay with the GM.

Explosives can also be planted on vehicles (car bombs, charges under a seat, axle charges): see [[Combat]].

## See also

- [[Combat]]
- [[Character Sheets and Dice]]
- [[Gear and Inventory]]
- [[The Matrix]]
- [[Maps and Vision]]
- [[Shop and Lifestyles]]
