# House rules

Every table plays SR5 **by the book** by default. When your group prefers a different take on a rule, the GM can turn
on a **house rule** for that table. Each house rule is a named switch, and the app then computes that rule the house way
for everyone: the dice, the reload, the action spent, the log line.

House rules belong to a table. Two campaigns on the same server can make different choices.

## Turning a house rule on or off (GM)

1. Open **Settings** (*Réglages*) and find the **House rules** panel (*Règles maison*).
2. Each rule has a switch, a short description, and the book rule it **overrides** (*Remplace :*) as a 📖 chip. Click
   the chip to open the rulebook at that page.
3. Flip the switch. The change applies right away for every player, and the log says
   « House rule on: … » or « House rule off: … » so the whole table knows.

A badge on each row shows where the table stands: **as written** (*règle du livre*) or **house rule** (*règle maison*).
Only the GM can change them. Players and [[Table Displays]] follow the GM's choice.

## The house rules

| House rule | Default | Book rule it replaces | What changes |
|---|---|---|---|
| **Internal magazine fills in one Complex Action** (*Le magasin interne se remplit en une action complexe*) | off | SR5 p. 163: each Complex Action loads as many rounds as the character's Agility into an internal magazine (m) | Reloading a **firearm** with an internal magazine fills it in one Complex Action. Crossbows and heavy weapons (assault cannons, grenade and missile launchers) keep the book rule. |

### Example: the Beretta Northstar

The Northstar (Street Lethal p. 39) holds `6(m)x2`: two **built-in** tubes of 6 shells that you switch between. Its
"additional magazine" is the second tube, not a spare clip, so it can't be swapped like one.

- **By the book:** a runner with Agility 5 loads 5 shells with one Complex Action (5/6). The 6th shell takes a second
  Complex Action. The reload dialog and the log say one more action is needed.
- **With the house rule on:** one Complex Action fills the tube (6/6).

Each reload fills only the tube in use. Switch tubes first to reload the other one.

## Suggesting a new house rule

House rules are added to the app one by one, so each is computed properly everywhere it matters. To ask for one, open
an issue on GitHub with the rule, the book and page it changes, and how your table plays it.

For developers, how to add one to the code is in
[docs/modules/house-rules.md](https://github.com/MathisLeclair/shadowrun-table/blob/main/docs/modules/house-rules.md).
