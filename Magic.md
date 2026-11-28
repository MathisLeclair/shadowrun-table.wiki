# Magic

The **Magic** (*Magie*) tab is the awakened character's cockpit: tradition and Drain, spellcasting with Force and
targets on the map, sustained spells, spirits (summoning, binding, banishing), the astral plane, foci, metamagic and,
for the GM, ritual spellcasting. It follows the SR5 core book's Magic chapter (SR5 pp. 278-326). The dice, limits,
Drain, the −2 for sustaining and the attack pipeline for combat spells are automated; the narrative effect of most
non-combat spells is left to the GM, who sees the hits in the log.

![The Magic tab for a player: tradition, Drain, astral, foci, spirits and spells](images/magic-cockpit.png)
*The Magic tab for a player: tradition, Drain, astral, foci, spirits and spells.*

## Who sees what

- **Players** see the Magic tab when one of their characters is awakened (Magic above 0): one cockpit per awakened
  character, with tabs when there are several.
- **The GM** sees four tabs: **Overview** (*Vue d'ensemble*), **Active spells** (*Sorts actifs*), **Ritual**
  (*Rituel*) and **Cockpit** (open any awakened character's cockpit).
- The character sheet's Magic section stays: its **Cast** button opens the same casting window, and a **Magic tab**
  (*Onglet Magie*) button jumps to the cockpit.
- A **Hints** (*Conseils*) panel suggests the next step to players; turn it on or off with **Hints: on / off**.

## Tradition and Drain

Magicians, mystic adepts and aspected magicians need a **Tradition**. It sets the attribute added to Willpower to
resist Drain and the spirit type for each spell category (SR5 p. 279). The full list comes from Chummer (hermetic,
shamanic and the Street Grimoire / Forbidden Arcana traditions); Draconic and Romani resist Drain as Chummer does.

- **For players:** pick your tradition once in the cockpit if your character has none (or the Drain attribute of a
  custom tradition). After that only the GM can change it. Characters made in the app's character creator or imported
  from Chummer already have theirs.
- **For the GM:** change any character's tradition from the Overview.
- Adepts have no tradition and no spell Drain.
- The cockpit's **Drain** stat shows Willpower + the tradition's attribute; click it to roll a Drain resistance test.

## Casting a spell

Click **Cast** (*Lancer*) next to a spell. The casting window shows:

- the **Force** (1 to 2 × Magic); the Force is the test's limit, and **Push the Limit** with Edge removes it;
- the live **Drain Value** (the spell's formula at that Force, never below 2) and the dice pool;
- **Reckless Spellcasting** (Simple Action, +3 Drain);
- the targets: tokens of the map in view, with distance and warnings for no line of sight, out of reach (touch
  spells) or outside the area; for an area spell, its centre (radius = Force metres);
- **Spirit aid** from a bound spirit and a **sustaining focus**, when you have them.

The roll is Spellcasting + Magic [Force] (SR5 p. 281). Drain is Physical when your hits exceed your Magic, otherwise
Stun (SR5 p. 282). By default Drain is resisted and applied right after the cast; the GM can untick **Resist Drain
automatically** (*Résister au Drain automatiquement*), and casters then resist it from **Drain to resist**
(*Drain à résister*) in the cockpit. Glitches are logged as a reminder for the GM. Line of sight, touch and area are
only checked for players. Casting several spells in one action (split pool) stays manual.

### Combat spells

A combat spell that hits creates an attack in the attack tray for each target, like a weapon (SR5 p. 283):

- **Direct** spells: the target resists with Body (physical) or Willpower (mana); net hits are the damage, no soak.
- **Indirect** spells: the target defends as against a ranged attack, then soaks Force + net hits with armor,
  AP −Force. Elemental spells log a reminder of their side effects (SR5 pp. 170-171), applied by the GM.
- Mana spells cannot affect drones, IC or hosts.

### Other spells

When a spell is resisted (detection, illusion, manipulation, Decrease [Attribute]…; SR5 pp. 285-292), each target rolls
its resistance from the tray and the net hits are logged. Objects use the Object Resistance table (3 / 6 / 9 / 15,
SR5 p. 295). Spells without a resistance test count the caster's hits alone. Counterspelling dice are added by hand as
a modifier.

Heal and Stabilize are applied: Heal heals one Physical box per hit, Stabilize works when the Force covers the overflow
(SR5 pp. 288-289).

## Sustained spells

A sustained or permanent spell with at least one hit is sustained unless you untick it.

- Each spell you sustain gives −2 dice on all your tests except damage resistance (SR5 p. 282). The cockpit shows the
  count and the penalty.
- **Sustained spells** lists yours, with **Drop** (*Relâcher*); **Spells on <name>** lists those affecting you.
- Permanent spells count down Force Combat Turns, then become permanent.
- Armor (+hits to armor) and Combat Sense (+hits to defense) are applied to the target automatically; other effects are
  the GM's.
- **For the GM:** **Active spells** lists every sustained spell at the table, with **Drop**.

## Spirits

The cockpit's **Spirits** (*Esprits*) panel handles everything about spirits (SR5 pp. 300-304).

- **Summon** (*Invoquer*): choose one of your tradition's spirit types, the Force (up to 2 × Magic) and optional powers
  (one per 3 Force). Summoning + Magic [Force] against the spirit's Force; net hits are services; Drain is twice the
  spirit's hits. You can have one unbound spirit at a time.
- A summoned spirit is a real character: its sheet, token, rolls and combat entry are controlled by the summoner's
  player. It starts on the astral plane.
- **Materialize** / **Dematerialize**, **Join the fight** (the whole fight is one service), **Use a service**,
  **Release** (*Libérer*).
- **Attack**: its natural attacks (unarmed, Energy Aura, Elemental Attack, Engulf, Natural Weapon) are on its sheet as
  weapons (SR5 pp. 396-399). While not materialized it uses an astral attack instead.
- **Bind** (*Lier*): Binding + Magic [Force] against Force × 2, using up Force × 25 drams of reagents carried in the gear
  (SR5 p. 300). Up to Charisma bound spirits. Bound spirits stay at sunrise; **Send to rest** / **Call** sends one away or
  brings it back.
- Bound spirits can give **Spirit aid** (their Force in dice on a spell of their category) or sustain a spell for you:
  **Give to <spirit>** on a sustained spell removes your −2 for Force Combat Turns (SR5 p. 302).
- **Banish** (*Bannir*): any spirit in sight, yours or an enemy's; each net hit removes a service (SR5 p. 301).
- A spirit whose condition monitor fills up is disrupted and leaves.
- **For the GM:** **Sunrise / sunset** (*Lever / coucher du soleil*) sends every unbound spirit home; the game has no
  clock, so you decide when.

## The astral plane

The **Astral plane** (*Plan astral*) panel (SR5 pp. 312-315):

- **Perceive** (*Percevoir*): for magicians and adepts with Astral Perception. You become dual-natured.
- **Project** (*Projeter*): magicians only. Your body's token stays behind, marked as an empty body, and an astral token
  appears next to it. Your astral form uses Logic, Willpower, Intuition and Charisma in place of Agility, Body, Reaction
  and Strength, and astral initiative is Intuition × 2 + 3D6. **Back to the physical plane** ends it.
- **Astral attack** (*Attaque astrale*): Astral Combat + Willpower [Astral] against Intuition + Logic, no armor.
- Astral tokens are drawn faded with a dashed halo. Players only see them when the token is one of their characters
  (spirits included) or when one of their characters is astrally active.
- Mana barriers, astral tracking and what assensing reveals stay with the GM.

## Foci

The **Foci** (*Focus*) panel lists your foci (SR5 pp. 318-320):

- A newly bought focus must be bonded: **Bond (n karma)** sends a training request to the GM (Force × 2, × 3 or × 6
  karma depending on the kind). The limits (no more bonded foci than Magic, total Force up to Magic × 5) are checked.
- Only a bonded focus switched **active** counts. Applied effects: spellcasting, counterspelling and ritual foci (dice
  on their category), summoning and binding foci, power foci (+Force to Magic), weapon foci (dice with their weapon and
  in astral combat) and sustaining foci (no −2 for one spell, chosen in the casting window).
- The panel warns when the active foci's Force exceeds your Magic (focus addiction risk).
- "Only one focus per test" is not enforced; banishing, qi and metamagic foci are the GM's.

## Metamagic

Initiates see a **Metamagics** (*Métamagies*) panel with their grade and each metamagic's rule (SR5 pp. 325-326).
Applied: Centering (+grade on Drain resistance), Shielding (+grade on Counterspelling), **Quicken** (spend karma to make a
sustained spell permanent without the −2), and Spell Shaping (resize an area spell in the casting window, −1 die per
metre). Adept Centering, Masking, Flexible Signature and Fixation are text for the GM.

## Adepts

The cockpit lists adept powers with the power points used against Magic. Powers with a numeric bonus (such as Improved
Reflexes or Mystic Armor) are applied to the sheet when bought. Power points and initiation are bought through
advancement.

## For the GM: ritual spellcasting

The **Ritual** tab (SR5 pp. 295-296): pick the leader (a character with Ritual Spellcasting), the ritual, the Force, the
participants and any extra offerings, and confirm the lodge is strong enough. **Seal the ritual** (*Sceller le
rituel*) rolls everyone: participants help by teamwork (−2 dice for another tradition), the leader rolls against Force
× 2, and everyone resists Drain. Reagents are used up. **The ritual fails** (*Le rituel échoue*) applies the failure
Drain. The ritual's time, spotters and effect are yours.

## A typical cast

1. A mage opens the **Magic** tab, picks Manabolt and clicks **Cast**.
2. She sets Force 5, picks the ganger's token (in line of sight) and chooses a bound spirit's aid.
3. The roll gets 4 hits; the ganger resists with Willpower in the attack tray and takes the net hits.
4. Drain is rolled automatically: 3 boxes of Stun, already on her monitor.
5. Next turn she casts Armor on the samurai and keeps it sustained; her −2 shows in the cockpit until she gives it to
   her spirit.

## See also

- [[Combat]] (attack tray, initiative)
- [[Character Sheets and Dice]]
- [[Character Creation and Advancement]] (spells, initiation, focus bonding)
- [[Maps and Vision]] (tokens, line of sight)
- [[Gear and Inventory]] (foci, reagents)
- [[The Matrix]]
