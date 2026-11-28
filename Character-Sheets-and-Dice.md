# Character Sheets and Dice

Every runner and NPC at the table has a full Shadowrun 5 sheet: attributes, skills, limits, condition monitors, Edge, gear, qualities and more. The sheet is not just a record — click almost any number to roll it. The server rolls the dice, works out the pool and the limit with every modifier your qualities, 'ware, powers and gear give, applies wound modifiers, and posts the result in the shared log for everyone (or only the GM) to see. This page covers the sheet itself, rolling, Edge, automatic modifiers, rulebook links, damage and healing.

## The sheet

![A player's sheet: attributes, derived values with their book page, condition monitors](images/sheet-summary.png)
*A player's sheet: attributes, derived values with their book page, condition monitors.*

Players open their character from **My sheet** (*Ma fiche*); the GM sees every sheet in **Characters** (*Personnages*). A sheet is split into tabs:

- **Summary** (*Résumé*) — attributes, limits, initiative, derived values, condition monitors and Edge.
- **Skills** (*Compétences*) — active and knowledge skills, with specializations.
- **Combat** — ready weapons, armor, martial arts, afflictions and running effects.
- **Magic** (*Magie*) and **Matrix** (*Matrice*) — shown only to characters who need them.
- **Gear** (*Équipement*), **Inventory** (*Inventaire*) — see [[Gear and Inventory]].
- **Contacts & SIN**, **Qualities** (*Qualités*), **Notes**, **History** (*Historique*: the karma and nuyen ledger).
- **Runs** — a "passport" of stamps for completed runs, shown once the runner has one (and always to the GM).

Augmented attributes show their base value and the bonus, and hovering a derived value (a limit, initiative, armor, a monitor) shows where each part comes from.

### Who can change what

- **Players** can change, on their own character: current damage, current Edge, which armor is worn, which weapons are ready, item locations, gear switched on or off, notes, portrait, biography and colour. A player can lower a quantity (ammunition loaded, items used) but only the GM can raise one.
- **Attributes, skills, karma, nuyen and qualities** change only through a GM edit, the shop or training (see [[Character Creation and Advancement]] and [[Shop and Lifestyles]]).
- **The GM** has a **GM edit mode** (*Mode édition MJ*) on every sheet, keeps private **GM notes** players never see, and can hide NPCs from players.
- Players see their own sheet in full; other runners appear without their notes, ledger or bank details, and NPCs only as a name and portrait.

### Portrait

The owner or the GM clicks the portrait to upload a picture. A square crop dialog lets you drag and zoom; the round guide shows how it will look as a map token. **Keep original** uploads the file as is (useful for animated GIFs), and the ✂ button recrops the current portrait.

## Rolling dice

![Clicking a skill opens the roll: pool, limit, specialization, Push the Limit; the result goes to the log](images/sheet-roll.png)
*Clicking a skill opens the roll: pool, limit, specialization, Push the Limit; the result goes to the log.*

Click a skill, an attribute or a weapon to open the roll dialog. It shows:

- the **dice pool** (skill + attribute, specialization +2, wound modifier, every automatic modifier with its source);
- the **limit** that applies (Physical, Mental, Social, Astral, a weapon's Accuracy, or a deck attribute for Matrix tests), with its breakdown;
- the switches for conditional bonuses (see below), a free **Modifier**, and Edge options.

The result goes to the log in the right-hand dock, with hits, glitches and the applied modifiers.

**Limits (SR5 p. 46).** The app computes the limit for each test. Players can neither raise nor remove a computed limit; the GM can set any limit, or none (**Limit (0 = none)**).

**Wound modifiers (SR5 p. 169).** They always apply to a player's skill and attribute rolls (and to initiative), except damage resistance tests. Only the GM can switch them off for a roll. Pain tolerance qualities change them automatically.

**Attribute-only tests (SR5 p. 152).** Composure, Judge Intentions, Memory, Lift/Carry, defense, soak, drain resistance and similar tests are recognised, so bonuses that only apply to them are counted.

**Quick rolls in the log.** The **Dice roller** (*Lanceur de dés*) and the chat accept commands: `/r 12` rolls 12 dice, `/r 12 l4` with a limit of 4, `/r 12 !` with Edge, and `/w name message` whispers.

### Secret rolls

The GM can tick **Secret roll (visible to the GM only)** (*Jet secret (visible du MJ seulement)*): the result goes only to the GM's log. Rolls made for hidden NPCs stay GM-only as well.

### Edge (SR5 p. 56)

Edge is shown as pips on the summary tab; the owner or the GM clicks them to adjust the current value.

- **Push the Limit** (*Repousser les limites*) — chosen before the roll: adds your Edge to the pool, sixes explode, the limit is ignored, and 1 Edge is spent.
- **Second Chance** (*Seconde chance*) — chosen after the roll, from the result in the log: rerolls every die that is not a hit, for 1 Edge. It cannot remove a glitch, and is not available on SIN checks or on rolls made by a contact.
- **Refreshing Edge** — the GM's **Rest** (*Repos*) button on the Characters page refreshes the Edge of every active runner and heals their Stun damage.

### 3D dice and roll effects

![Optional 3D dice](images/dice-3d.png)
*Optional 3D dice.*

Rolls are thrown as 3D dice on screen, landing on the values the server rolled, followed by a banner with the hits and any glitch. Each browser chooses with the 🎲 button in the log bar whether to see every roll it can see, only its own, or none. A ⚡ button next to it controls the "roll drama" effects: a gold sweep when Edge is used, a flicker for a glitch (more than half the dice show 1, SR5 p. 45) and a heavier effect for a critical glitch. Click cycles all / mine / off; right-click toggles their sound. Users who prefer reduced motion get a simple banner instead.

## Automatic modifiers

Qualities, cyberware and bioware, adept powers, worn armor and its mods, weapon accessories, martial-art techniques, gear that is switched on and running drugs or patches all add their bonuses to rolls, limits and derived values automatically, using the same data as Chummer. For example, a visible outfit with a +2 Social limit shows the limit as "9 (11 if visible)" on the sheet, and a Con test adds it when the switch is on.

- **Switches.** Conditional bonuses appear as switches in the roll dialog, for example **Outfit visible** (*Tenue visible*) or **Wireless bonuses on** (*Bonus sans fil actifs*). Wireless bonuses always need that switch. The app remembers your switches per character. A condition the app does not recognise becomes its own switch: it is never applied silently.
- **Unchecking bonuses.** Players may leave a bonus out of a roll; penalties always apply. The GM may leave out anything.
- **Gear switch.** Gear with an effect has an **active** (*actif*) switch on its row; it only counts while on.
- **Choices.** Items such as "+1 to a skill of your choice" need a choice set by the GM in edit mode; until then the bonus is shown but not applied.
- **One outfit at a time.** Only your best non-stacking armor counts, plus pieces that stack (helmet, shield), each with its mods. 'Ware and power attribute bonuses are capped at +4. Weapon accessories of the same kind (two recoil systems) count only the best one.
- **Smartgun.** A smartgun is shown as a badge with its note (+2 dice wireless); add it to the roll yourself.

**Not automated** (shown, or left to the GM): resistances and immunities, reach and unarmed damage bonuses, attribute maximums, reputation, living persona attributes and special glitch rules (Gremlins, Social Stress). Qualities the app cannot fully apply are marked **not automated** (*non automatisé*) or **partly automated** (*en partie automatisé*) on the sheet; the GM applies the rest by hand.

## Rulebook page chips

Nearly every element links to its rulebook page with a 📖 chip: skills, rules boxes on the sheet (limits, initiative, condition monitor, Edge…), every item, power, spell, quality and accessory, the roll dialog's modifier lines, shop rows, the character creator and the Matrix actions. Clicking a chip opens that page in the rulebook viewer. When the server does not have that book, the chip is dashed and only names the book and page. See [[Campaign Tools]] for the rulebook viewer.

## Damage

Physical and Stun damage fill the condition monitors; Stun overflow rolls into Physical, and Physical overflow beyond the track counts towards death (SR5 p. 169). Most damage arrives through the combat tools ([[Combat]]). The owner or the GM can also enter a number and use the quick buttons under the monitors: **Physical** and **Stun** add damage, **Heal P** (*Soigner P*) and **Heal S** (*Soigner É*) remove it (Physical heals overflow first).

## Healing

The **Treat** (*Soigner*) button under the condition monitors (also in a medkit's **Use ▾** menu and the combat dock's **Gear ▾** menu) opens the treatment dialog. Choose the patient (yourself, the targeted token or an adjacent one), the test, the medkit, the conditions and the damage track; the dialog previews the automatic dice modifiers before you roll.

- **First Aid (SR5 pp. 205-206)** — First Aid + LOG [Mental]; net hits heal boxes, at most your First Aid rating, halved through full-body armor. Needs a medkit, even an empty one (−3). Once per set of wounds, not after a Heal spell, not more than an hour after the wounds (the GM can **Ignore the one-hour window**), and not while the patient is bleeding out.
- **Medicine (SR5 pp. 207-208)** — once per set of wounds, out of combat. The hits are added as dice to every recovery roll until the GM clicks **Stop care** (*Arrêter les soins*). A wireless medkit can treat **Unattended** (the medkit alone).
- **Stabilize (SR5 p. 209)** — for a patient with overflow damage; −2 per earlier attempt.
- **Healing modifiers (SR5 p. 208)** — conditions, missing or **Improvised supplies**, **Remote treatment**, **Uncooperative patient**, an Awakened or Emerged patient and implants are added automatically, along with the healer's wound modifiers. Teamwork assistance is rolled by hand.

Badges under the monitors show the patient's state: bleeding out (with the interval), **Stabilized**, **First Aid done**, **Healed by magic**, Medicine dice, and rest days lost.

**Bleeding out.** During a fight, a patient with overflow who is not stabilized takes one more box every BOD minutes, counted automatically. Outside combat there is no clock: the GM adds boxes with **Bleed** (*Hémorragie*).

**Natural recovery (SR5 p. 207).** When the GM advances days in the downtime panel with **Rest and recover** (*Repos et guérison*) ticked, every wounded runner rolls recovery day by day: Stun first (BOD + WIL), then Physical (BOD × 2), with Medicine dice added, glitches costing a day. One log line sums up what was healed. NPCs recover too only if the GM turns that on. The downtime panel is described in [[Character Creation and Advancement]].

**Magic.** The Heal and Stabilize spells cast from the Magic tab heal boxes or stabilize the patient, with the same once-per-set limits ([[Magic]]).

## See also

- [[Gear and Inventory]]
- [[Combat]]
- [[Magic]]
- [[Character Creation and Advancement]]
- [[Chummer and Foundry Import]]
