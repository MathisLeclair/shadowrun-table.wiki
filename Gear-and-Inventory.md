# Gear and Inventory

Everything a runner owns lives on their sheet: weapons, armor, implants, gear and vehicles. Shadowrun Table tracks more than a list: weapons have magazines that empty and reload from the ammunition you actually carry, items sit in places (on you, in a backpack, in the car, at the safehouse), and consumables do things — a medkit treats wounds and runs out of supplies, a drug kicks in after its onset time and crashes later, a slap patch applies its effect. This page explains how to manage and use gear at the table.

## Item names in French and English

Items bought in the shop or imported from Chummer or Foundry are linked to the gear catalogue, so each one shows its name and category in the viewer's language: a French player sees "Sac de sport", an English one "Duffel Bag". Firing modes and damage codes follow the language too (SS/SA/BF/FA in English, CC/SA/TR/TA in French). An item the GM renamed keeps its custom name; hovering a row shows the other name.

## Weapons, ammunition and firing

Ranged weapons with a magazine show their rounds loaded and maximum on the sheet.

- **Firing.** Rolling an attack with a weapon uses the rounds of the chosen fire mode (SR5 p. 179: 1 for single shot / semi-auto, 3 for a burst, 6 for full auto, 10 for a complex full-auto burst, 20 for suppressive fire). With fewer rounds than the mode needs, the weapon fires what is left and the reduced defense modifier or narrower suppressive area is applied (SR5 p. 180). An empty weapon refuses to fire: **Not enough ammo — reload**. The GM can **Fire anyway**.
- **Grenades and thrown weapons.** Each throw uses one from the stack; the last one removes the item. Grenades, Molotovs or throwing knives bought as gear are moved to the weapons list automatically.
- **Reloading.** The ↻ **Reload** (*Recharger*) button takes rounds from compatible ammunition you carry or have in a bag — never from a vehicle or safehouse. If you have a spare clip for that weapon, it is a clip change; otherwise rounds are loaded one by one. The action cost follows the weapon's reload type (SR5 p. 163, slightly simplified: a clip change is one Simple Action). The ammunition box's count goes down.
- **Changing ammunition.** When you load a different kind of rounds, the ones taken out go back to a box of their kind. If you only carry another kind, ↻ opens a chooser instead of reloading at once.
- **Several magazines.** A weapon with Additional Clip/Magazine accessories (for example a Beretta Northstar) keeps one magazine per clip, each with its own rounds and ammunition. A badge such as "C1/2" shows which is in use, and ⇄ **Switch magazine (Free Action)** moves to the next.

**For the GM:** the GM can reload without ammunition (**Reload without ammunition (GM)**) and raise quantities; players can only lower them.

## Ready weapons

Each weapon is **ready** or **stowed** (*prête / rangée*); click the badge to switch. The Combat tab and the roll dialog list only ready weapons unless you tick **Also show stowed weapons** (*Montrer aussi les armes rangées*). By default your first carried ranged and melee weapons are ready. More than two ranged plus two melee weapons ready triggers a warning, never a block. Unarmed attacks are always ready.

## Containers and locations

The **Inventory** (*Inventaire*) tab shows one card per place, starting with **Carried** (*Sur soi*). Drag an item onto another card to move it.

- **Create a container** with **New container (backpack, car trunk…)** and pick its **Container type** (*Type de contenant*): worn (holster, vest — counts as carried), bag, vehicle, safehouse or other.
- **What counts.** Items stored in a bag, a vehicle or a safehouse do not count: weapons are not ready, armor is not worn, gear is inactive. Readying or wearing something from a bag takes it out automatically; something left in a vehicle or safehouse is out of reach for players until they move it.
- **Carry bags.** Buying, adding or importing a backpack, duffel bag, suitcase or briefcase opens a matching container right away. Bags from Chummer arrive with their contents inside.
- **Deleting a container** sends its contents back to **Carried**.

**For players:** you can create containers and move items freely. You cannot change the type of a vehicle, safehouse or other place, nor delete one that still holds items. Taking an item out of one is allowed and noted in the log so the GM sees it.

**Imports:** Foundry inventories and Chummer locations become containers, and items keep their place. See [[Chummer and Foundry Import]].

## Using gear

Items that can do something have a **Use ▾** (*Utiliser ▾*) menu on their inventory row (for the owner or the GM), also available in combat from the dock's **Gear ▾** (*Matériel ▾*) menu. Choosing an action opens a dialog with its cost in combat (for example "Simple Action · Use simple device"), the uses or quantity left, the 📖 rulebook reference, the target and, for actions that roll, a modifier and Edge.

- **Reach.** The item must be carried or in a bag (an item in a bag is taken out when used). Players cannot use what is in a vehicle or at the safehouse.
- **Targets.** Actions on someone else need their token adjacent to yours when both are on the same map; off the map, they are allowed.
- **Charges.** A stack loses one unit per use; items with uses lose a use. The charge is taken even if the test fails.
- **Combat cost.** In a fight the action is recorded against your Action Phase; going over budget is flagged, not blocked ([[Combat]]).
- **Generic consumables.** Drugs and toxins the app has no rules for get **Use one** (*En utiliser un*): it decrements the stack and shows the book reference; the GM applies the effects, for example with a custom effect.

### Medkits

A medkit shows its uses (for example "4/6 uses"; SR5 p. 450: restocked after Rating uses). Its menu offers **First Aid**, **Stabilize** and **Medicine**, which open the treatment dialog described in [[Character Sheets and Dice]]. A medkit works even empty, at −3 dice.

- **Restock** (*Réapprovisionner*) uses one Medkit Supplies item carried or in a bag. The GM can **Restock without supplies (GM)**.
- The medkit in use is switched on, so its bonuses count (+Rating to the Mental limit, +Rating dice when wireless). The app applies the limit bonus to Medicine as well as First Aid, as Chummer does.
- In combat, a medkit not yet applied costs an extra Complex Action.
- A Savior Medkit (CF p. 154) acts as a Rating 6 medkit for one use and keeps trying to stabilize a dying patient for five minutes.

### Devices

Jammers, the white noise generator and the biomonitor have **Switch on / off** (*Allumer / éteindre*), or **Wireless on / off** for the biomonitor. Their zones are drawn on the map and affect Matrix noise or Perception automatically ([[Maps and Vision]], [[The Matrix]]). A biomonitor warns the wearer's players and the GM when the wearer goes down, and tells the GM if a DocWagon contract is alerted; the trauma team's arrival is up to the GM. A Keycard Copier can **Forge a keycard** out of combat, used to open maglocks.

## Drugs

The ten core drugs (SR5 pp. 411-412: Bliss, Cram, Deepweed, Jazz, Kamikaze, Long Haul, Nitro, Novacoke, Psyche, Zen) have **Take a dose** (*Prendre une dose*), on yourself or an adjacent character.

- The effect starts after the drug's onset time and lasts its duration (rolled, or based on the user's Body).
- Attribute and initiative dice bonuses are added to the sheet while it runs and removed at the end; limit and dice pool modifiers apply to rolls.
- When it wears off, the crash starts automatically (Jazz leaves you disoriented, Kamikaze and Nitro deal unresisted Stun…).
- Roleplay effects (Bliss thresholds, Long Haul's sleep, Deepweed's astral perception) are shown on the effect card with their book reference.
- A second dose of a drug that is still running can only be given by the GM.

Where Chummer's data disagrees with the book for a drug (Bliss, Deepweed, Kamikaze, Novacoke, Zen), the app follows the book.

## Slap patches and syringes

Patches have **Apply**; a Chem patch and a Disposable Syringe have **Load a dose** (*Charger une dose*) then **Apply** or **Inject** (*Injecter*) (SR5 pp. 450-451).

- **Stim** heals Rating Stun now, then deals Rating + 1 Stun when it wears off; no natural recovery while it runs.
- **Tranq** makes the target resist Rating Stun with Body alone.
- **Trauma** works only on a patient who is bleeding out: it stabilizes them, at once if wireless.
- **Antidote** adds Rating dice to Toxin Resistance tests for 20 minutes.
- **Chem patch / syringe** is loaded with a drug or toxin you carry. A drug gives its effect; an injection toxin such as Narcoject makes the target roll its Toxin Resistance test ([[Combat]]).

**Unwilling targets (SR5 p. 451).** On a hostile target, or one the GM marks unwilling, applying a patch or injecting becomes a melee touch attack (Unarmed Combat + AGI, a Complex Action). The item is used only on a hit.

## Timed effects

Running drugs, patches, crashes and custom effects appear as cards under **Effects** (*Effets*) on the sheet's Combat tab, and as icons on the combat tracker. Each card shows the time left ("takes effect in 10 min", "~38 min", "paused: combat"), its modifiers and the crash to come; ✕ ends it now.

- **Time.** Effects count down in real time out of combat. During a fight they pause and lose 3 seconds per Combat Turn. Advancing downtime days ends short effects and counts down longer ones.
- **For the GM:** **+ Effect** (*+ Effet*) adds a custom timed effect (limits, dice, attributes, initiative, wound thresholds, Stun at the end), and the GM can end an effect without its crash.

## Addiction

Addiction is **not automated** (SR5 p. 414). Each dose is counted, and the GM gets a private reminder with the substance's addiction rating, threshold, type and how often a test is due. The GM can roll it from **Addiction test** (*Test d’addiction*) on the Combat tab (LOG + WIL and/or BOD + WIL against the threshold). Gaining or worsening the Addiction quality is done by hand.

## Accessories and mods

Weapon accessories, armor mods and vehicle mods appear under their item, with a 📖 chip each.

- **Weapons:** accuracy and recoil compensation are shown with accessories included, and accessory dice are added to attacks. The ⚙ button next to a weapon's accessories shows which mount each uses; the owner or the GM can switch an accessory on or off or move it to another free mount.
- **Armor:** rows show capacity used and the mods' armor bonus, which counts in your armor total.
- **Vehicles:** rows show mods and slots used.
- **Buying and fitting** new accessories and mods happens in the shop, for example **Customize weapons** (*Personnaliser les armes*), which checks mounts, capacity and slots ([[Shop and Lifestyles]]). The GM can also add them in edit mode, blank or from the catalogue.

## See also

- [[Character Sheets and Dice]]
- [[Combat]]
- [[Shop and Lifestyles]]
- [[Vehicles and Drones]]
- [[Chummer and Foundry Import]]
