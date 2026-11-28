# The Matrix

The **Matrix** (*Matrice*) tab gives deckers a cockpit built around SR5's Matrix rules (SR5 pp. 214-251): pick a
connection mode, arrange your deck's attributes, load programs, place marks and roll Matrix actions against hosts, IC,
devices and other characters' PANs. The app keeps track of the Overwatch Score, marks, Matrix damage and convergence.
The GM gets an overview of every persona, builds hosts with their IC, files and devices, and can link those devices to
doors, lights and cameras on the map so that a hack actually opens the door. What a hack *means* in the story is still
the GM's call; the app handles the dice and the bookkeeping.

## Who sees what

- **Players** see the Matrix tab for their characters. A character with a cyberdeck gets the full cockpit. A character
  with only a commlink gets a short **The Matrix, for you** panel: their defense pools against hackers, and the few
  Matrix actions they can still attempt. A character with neither is told to get one from the GM or the Shop.
- **The GM** sees four tabs: **Deckers**, **Hosts** (*Hôtes*), **Cockpit** and **Log** (*Journal*).
- Players only see hosts that the GM made visible, that they are inside, or that they have a mark on. A host's rating,
  IC, files and devices stay hidden until the decker learns them (see Matrix Perception below).

## The decker cockpit

![The decker cockpit: connection mode, ASDF, programs, Overwatch Score, marks and Matrix actions](images/matrix-cockpit.png)
*The decker cockpit: connection mode, ASDF, programs, Overwatch Score, marks and Matrix actions.*

### Connection mode

Choose **Offline**, **AR** (*RA*), **Cold-sim VR** (*RV froide*) or **Hot-sim VR** (*RV chaude*) under
**Connection mode** (*Mode de connexion*). Each button shows the initiative you would get:

- **AR**: physical initiative, no biofeedback.
- **Cold-sim VR**: Matrix initiative, Stun biofeedback.
- **Hot-sim VR**: +2 dice on Matrix actions, Physical biofeedback.

If you are in a fight, your initiative mode in the combat tracker follows the connection mode
(Matrix initiative: SR5 p. 231).

### Deck attributes (ASDF)

Your deck's Attack, Sleaze, Data Processing and Firewall are shown as four boxes. **Drag one box onto another to swap**
them, as a cyberdeck allows. A commlink cannot swap. Matrix limits are your deck's attributes: physical, mental and
social limit modifiers do not apply.

### Programs

The **Programs** (*Programmes*) panel lists the programs you own and your free slots. **Load** or **Unload** them; each
one shows its effect. Many programs are applied automatically (Signal Scrub against noise, Baby Monitor to see your
Overwatch Score, and Data Trails programs such as Crash, Paintjob, Tarball and Swerve). Programs whose effect depends on
the situation are shown with their rule and left to the GM.

### Matrix actions

The **Matrix actions** (*Actions matricielles*) list opens an action window with:

- the target (hosts, IC, files and devices you know of, personas, spotted PAN devices, or **Other target…**);
- the marks the action needs and, for Brute Force or Hack on the Fly, how many marks to try to place (with the penalty
  for 2 or 3 marks);
- the dice pool broken down (skill, attribute, modifiers, noise, hot-sim bonus) and the limit;
- **Edge: Push the Limit** (*Chance : repousser les limites*).

Actions are tagged **Legal** or **Illegal**. On an illegal action, the defender's hits are added to your Overwatch
Score. Defense rolls are made automatically from the target's stats. The list covers the core book's Matrix actions
(SR5 p. 237 onward), from Brute Force and Data Spike to Crack File, Control Device and Jack Out.

Other cockpit pieces:

- **Marks** you placed, and **Marks on me** (*Marques sur moi*) placed on you.
- Your **Matrix Condition Monitor** (*Moniteur matriciel*), Matrix damage and biofeedback resistance. **Reboot deck**
  (*Redémarrer le deck*) resets your Overwatch Score to 0; a bricked deck waits for the GM's **Repair deck**.
- **Full defense** (*Défense totale*) adds Willpower to your defense until you end it.
- **Jack Out**: if IC has link-locked you, you cannot jack out normally.
- A **Jammed +n** (*Brouillé +n*) chip when a jammer on the map adds noise (see below).
- **Hints** (*Conseils*): a panel suggesting what to do next. Turn it on or off with the **Hints: on / off** button
  (players only, remembered per browser).

### Files and paydata

Inside a host you can crack, read, edit or copy files. A copied file goes to your **Paydata** (*Données récupérées*)
list, where **Share** (*Partager*) turns it into a party note in the **Matrice** folder of the Notes so the whole team
can read it. Protected files and data bombs are tracked; the GM writes what the file actually contains.

## Overwatch Score and convergence

- Every illegal action adds the defender's hits to your Overwatch Score (OS).
- With the GM's **OS timer** (*Minuterie du SO*) setting on, +2D6 OS is added for every 15 real minutes online
  (SR5 p. 232), applied at your next Matrix action.
- With **Hide the OS from players** (*Cacher le SO aux joueurs*) on, deckers only see their last **Check Overwatch
  Score**, unless they run Baby Monitor.
- **Convergence** at OS 40 (30 with the Wanted by GOD quality; SR5 pp. 232, 247): on the grid, 12 DV of Matrix damage,
  a forced reboot, marks lost and your physical location known. Inside a host, the host instead puts 3 marks on you,
  goes on alert and launches its next IC; you stay online, but **leaving the host** brings GOD's convergence at once.
- The cockpit warns you when convergence is imminent.

## Agents

If your character owns an Agent (bought from **Shop > Software**), the cockpit's **Agent** panel lets you set it up and
load it (it takes a program slot). It shares your deck, programs, marks and Overwatch Score, and rolls its Rating × 2.
The action window then offers two extra buttons:

- **Have my agent assist** (*Faire assister mon agent*): SR5 teamwork (p. 49). The agent's hits become a bonus for your
  next action of the same skill (bonus dice, +1 limit).
- **Let my agent act** (*Laisser mon agent agir*): the agent performs the action itself.

A loaded agent also gets its own entry in the combat tracker while you are in a fight.

## Matrix Perception and Matrix Search

Hits on these tests never reveal anything on their own: the GM decides what you learn.

- **Matrix Perception** (*Perception matricielle*, SR5 p. 241): one piece of information per net hit. On a host: its
  rating and attributes, its devices and, from inside, its active IC and files. On a character: their commlink's
  ratings and the devices of their PAN. During a fight with no target picked: the PANs of the NPCs around.
- **Matrix Search** (*Recherche matricielle*, SR5 p. 241): say what you are looking for and how available it is. The
  threshold is 1, 3 or 6 with a base time of 1 minute, 30 minutes or 12 hours (1 minute inside a host); extra hits
  shorten the time, a failure costs the full time. Finding a hidden host, or the file that holds an answer, is a Matrix
  Search.

While the GM decides, your cockpit shows a waiting line.

**For the GM:** a popup shows the oldest pending result. For a perception the options are pre-ticked up to the hits;
tick what the decker learns, add a free answer if you like, then **Reveal** (*Révéler*). **Discard** (*Ignorer*) drops
it, **Later** (*Plus tard*) hides it for now. The decker's players and you see « X learns: … » in the log.

## Characters' PANs

Every character's wireless gear forms a PAN that deckers can attack: the commlink or deck is the persona itself, and
smart weapons, wireless cyberware and wireless electronics are slaved devices (SR5 pp. 233-235). Once a Matrix
Perception has spotted them, the cockpit's **PANs spotted** (*PAN repérés*) panel lists each NPC's devices with their
marks and state, and quick **Hack on the Fly**, **Control Device** and **Data Spike** buttons.

- A mark on a slaved device is also placed on its master; a slaved device defends with the better of its own and its
  master's ratings.
- **For the GM:** tick **Wireless off** (*Sans fil coupé*) on an item to take it out of the PAN. On an NPC's sheet you
  can set the PAN to online (default), offline (nothing to hack) or running silent (*Mode silencieux*: the decker must
  spot it first, with Matrix Perception opposed by Logic + Sleaze). The **Deckers** tab lists **Hacked PAN devices**
  (*Appareils de PAN piratés*) with a **Repair** button.
- What hacking a device does in the fiction (a blinded cybereye, a smartgun ejecting its clip) is up to the GM.

## Jamming and noise

A jammer switched on from a character's sheet puts a zone on the map (SR5 p. 441). Its noise drops with distance; only
the highest jammer counts. A Matrix action takes the noise at the decker's token, or at the target when it is a host
device linked to the map, added to any noise the GM sets by hand. Noise affects actions only, never defense or damage
resistance (SR5 p. 231). Walls and other noise sources are left to the GM.

## For the GM: personas, hosts and IC

### Deckers tab

![The GM's Deckers tab: every persona's Overwatch Score, noise and Matrix damage](images/matrix-gm-deckers.png)
*The GM's Deckers tab: every persona's Overwatch Score, noise and Matrix damage.*

Every persona at a glance: connection mode, Overwatch Score, marks, damage. You can set the OS, add **+15 min (2D6)**
in secret, trigger convergence, **Boot out** (*Éjecter*) a decker, reset a persona, or repair a bricked deck. From the **Cockpit** tab you can also give a character an agent. The
top of the page holds the table settings: **Hide the OS from players**, **OS timer** and **Automatic IC in fights**
(*IC automatiques en combat*: an alerted host launches its next IC at each new Combat Turn, SR5 p. 248).

### Hosts tab

- **New host** (*Nouvel hôte*): a name, a rating and a profile (Shell company, Hardened, Aggressive, Archive) that sets
  the attributes, optionally with the **Standard IC suite (Patrol active)**.
- **Visible to players (spotted on the grid)** or **Hidden from players**: a hidden host must be found by Matrix
  Search.
- **IC**: the full SR5 list (Patrol, Probe, Killer, Acid, Binder, Jammer, Marker, Crash, Tar Baby, Scramble, Track,
  Blaster, Black, Sparky). Launch them one by one or with **Next IC** (*IC suivante*). **Host turn**
  (*Tour de l'hôte*) makes an alerted host launch its next IC, then every running IC acts on an automatically chosen
  intruder. Calm hosts only run Patrol IC.
- A failed illegal action or an attack puts the host on alert automatically.
- **Spider to the fight** (*Araignée au combat*): adds the host's spider (a bestiary NPC decker) to the fight. You can
  drive it, or any NPC decker, from the **Cockpit** tab.
- **Files**: name, contents (what the decker finds), protection, data bomb, value. **Reveal to the players (Files)**
  turns a file into a handout for everyone.
- **Devices**: name, rating, offline, and a link to the map.
- **GM notes** and a **GM cheat sheet** (*Aide-mémoire du MJ*).

IC and loaded agents join the combat tracker automatically when a decker in the fight is in their host.

### Devices linked to the map

A host device can be linked to a door, a light or a camera zone of a map. **Control Device** or **Spoof Command** then
open, close, lock or unlock the door, or switch the light or cameras on and off, when the action succeeds. Rebooting,
formatting or bricking the device, or setting it offline, affects the light or cameras too. Camera zones are drawn on
the map as on or off.

The fastest way to set this up is the **Matrix host…** (*Hôte matriciel…*) button on a map's card (Maps tab): pick a
rating, a profile, the IC suite and the objects to slave. Lights and camera zones are pre-ticked; doors are left to you,
since the app cannot tell a maglock from a wooden door. The new host is hidden from players until found.

## Technomancers and what is not automated

- A technomancer's echoes are applied where they change numbers (NeuroFilter, Overclocking, Resonance [Program]…); the
  others are shown for the GM. Complex forms have no dedicated cockpit flow.
- Not in the app: Data Trails' new actions (Garbage In/Garbage Out, Trackback), AI actions, Bloodhound, Catapult and
  Shocker IC, deck modules and deep runs.

## A typical hack

1. The decker switches to **Hot-sim VR** and swaps Attack and Sleaze for a sneaky approach.
2. A **Matrix Search** finds the corp's hidden security host; the GM reveals it from the popup.
3. **Hack on the Fly** places a mark, then **Enter Host**.
4. **Matrix Perception** inside: the GM reveals the door device and a Patrol IC.
5. **Control Device** with the "unlock" command: the door on the map unlocks for the street team.
6. A failed action alerts the host; the GM clicks **Host turn** and Killer IC joins the fight.
7. The decker copies the paydata, **Share**s it with the team and gets out before the OS reaches 40.

## See also

- [[Combat]] (initiative, the combat tracker)
- [[Maps and Vision]] (doors, lights, zones)
- [[Gear and Inventory]] (commlinks, decks, jammers)
- [[Shop and Lifestyles]] (buying programs and agents)
- [[Campaign Tools]] (notes and handouts)
- [[Magic]]
