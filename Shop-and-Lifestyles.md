# Shop and Lifestyles

The **Shop** (*Boutique*) tab is where runners spend their nuyen: the full gear catalogue generated from Chummer data (with French names), SR5 Availability tests to find restricted gear, orders the GM can approve, resale, and upgrades fitted onto weapons, armor and vehicles. The same place sells **lifestyles**. Each lifestyle gets a real apartment plan, and the **Seattle** tab pins the runners' homes on a city map, district by district.

The shop is framed as dealing with a fixer, Cabana (from the *Project Lazarus* campaign the app was built for), so some labels name her (**Cabana's deals**, **Sell to Cabana**) whatever content your table uses.

## The catalogue

![The shop: the Chummer catalogue by category, availability, price, and an item's stats](images/shop-item.png)
*The shop: the Chummer catalogue by category, availability, price, and an item's stats.*

Sections: Weapons, Armor, Gear, Cyberware, Bioware, Vehicles & drones, Matrix, Magic, **Lifestyle** (*Train de vie*), plus the upgrade sections **Weapon accessories** (*Accessoires d'arme*), **Armor modifications** (*Modifications d'armure*), **Vehicle modifications** (*Modifications de véhicule*) and **Martial arts** (*Arts martiaux*).

- Search in French or English. Pick an item to see its stats, price, Availability and legality, and a 📖 chip with its book and page.
- Choose a rating and a quantity where the item has them.
- **'Ware grades**: cyberware and bioware can be bought as standard, alphaware, betaware, deltaware or used. The grade changes the Essence cost, price and Availability, and the item shows the effect on your Essence. The shop refuses an implant that would take your Essence to zero.
- **Add to cart**, then **Send the order** (*Envoyer la commande*) from the **Cart** (*Panier*), choosing which account pays (a SIN's account or credsticks, see [[Contacts and Social]]).

Bought items land on the sheet in the right place (weapons, armor, implants, vehicles, gear). Weapons arrive with their mount points and built-in accessories, armor with its capacity.

## Availability tests

To get gear with an Availability, a runner may have to find it first (SR5 p. 418):

- **Availability test** (*Test de disponibilité*): Negotiation + Charisma [Social] opposed by dice equal to the item's Availability. The roll uses the runner's gear modifiers, wounds, Social limit and Edge.
- **Delivery time** comes from the SR5 delivery table by price (6 hours up to 100¥, 1 day up to 1,000¥, 2 days up to 10,000¥, 1 week up to 100,000¥, 1 month above), divided by net hits. A tie finds it in twice the table time, and a critical glitch never finds it. A plain glitch is noted for the GM (unwanted attention is the GM's call).
- **Overpay** (*Surenchère*): offer +25% of the price per extra die. The surcharge is only paid if the item is actually bought.
- **Who searches?** (*Qui cherche ?*): the runner, or one of their contacts, who rolls their own Charisma + Negotiation with their Social limit plus Connection. A contact can only search if the GM has made a sheet (an NPC or a Bestiary template) with the same name.
- After a failure the cart shows when a new try is allowed in game (twice the table time). The app does not enforce it, because it has no game clock.
- No test is needed for the fixer's deals, lifestyles, or items with Availability 0.

Not implemented: the Run Faster qualities Black Market Pipeline and Made Man.

## For the GM: shop settings

- **Open / closed** shop.
- **Markup** (%) on catalogue prices, and **Resale rate** (%), 50% by default.
- **Max availability** (12 by default), and whether restricted (R) and forbidden (F) gear can be bought.
- **GM approval** (*Validation MJ*): **Never — purchases are immediate**, **R/F items and negotiated prices**, or **Always — every purchase and resale**.
- **Availability test** mode: off, optional (offered in the cart), or required (players must find the item before buying it). An Availability threshold sets which items need no test.
- Which catalogue sections are on sale.
- **Deals** (**Cabana's deals**, *Offres de Cabana*): hand-picked items or fixer offers with your own price, stock, notes and an optional struck-out price. They can be drafts hidden from players.
- **Orders**: approve or deny pending orders with a note to the player. The player is notified and can cancel an order while it waits.
- **Sell** or **Give** an item to a PC directly. GM gifts skip price and legality, but not the fit rules below.
- **Martial arts**: **Grant for free** (*Accorder gratuitement*), learned at once, with no karma and no training time.

## Selling

Runners can resell gear (**Sell**, *Revendre*) at the resale rate of the price they paid. Selling a weapon, armor or vehicle sells its installed parts with it. Built-in parts are worth nothing. An installed accessory or mod can also be sold on its own. Implant weapons are sold with their implant.

## Upgrades and fitting

Accessories and mods are bought for a specific item you own, and the shop checks that they fit:

- **Weapon accessories** need a free mount point (top, under, barrel…) on that weapon, counting its built-in accessories. No duplicates, and some accessories require or forbid certain weapon types. **Customize weapons** (*Personnaliser les armes*) shows a weapon's slots: pick a free slot and see the accessories that fit it. From there, or from the ⚙ button on the sheet, you can switch an accessory on or off and move it to another free mount.
- **Armor modifications** use the armor's capacity.
- **Vehicle modifications** use the vehicle's mod slots.
- Prices and Availability of many upgrades depend on the target (a cost based on the weapon's or armor's value, relative Availability such as "+2R").

## Martial arts

The **Martial arts** section lists the styles and their techniques with the karma, instruction cost and training time (Run & Gun p. 128). Choosing one sends a training request, handled like any other advance (GM approval, instructor, downtime). See [[Character Creation and Advancement]].

## Lifestyles

Lifestyles are bought in the shop's **Lifestyle** section with a number of **Months paid in advance**. The first one becomes the **Primary lifestyle**. A character can have several lifestyles, shown as cards in the sheet's **Contacts & SIN** tab.

- **Options** (garage, workshop, DocWagon, extra secure, dangerous area…) change the monthly rent. The cost is worked out the way Chummer does it. Buying an option costs only the rent difference for the months already paid.
- Options that **lower** the rent always wait for GM approval when a player buys them, whatever the approval setting.
- Pay rent for 1 to 24 months at a time from the inventory, choosing the account.

## Homes

Each lifestyle level (except Street) has hand-drawn apartment layouts. The 🏠 button on a lifestyle card (owner or GM) opens a chooser with previews:

- **The first pick is free.** Picking another layout of the same level is a move and costs one month of that level's rent. This is a house rule, since SR5 has no moving cost. Moves are free for the GM.
- Lifestyle options that are places (garages, workshop, yard, pool, gym, armory, panic room, escape tunnel…) are attached to the plan as extra rooms.
- Picking a flat creates a **real table map** that the GM can use for scenes at the runner's home. **Update the map** rebuilds it after options change, and **Open in Maps** lets the GM edit it. When a runner moves, the old map is kept as a former home.
- Players can view their own homes and the homes they are invited to. Hidden details (GM notes, hidden tokens) are not shown to them.

## The Seattle city map

The **Seattle** tab is always visible to the GM, and to players once the table has a city map. It shows the city with its traced districts and pins for the runners' homes.

- Click a district to zoom in. The side panel shows its name, its security rating where the core book gives one (Downtown AAA and the Redmond Barrens Z, SR5 p. 352) and the homes there. A home's own rating and response time come from its lifestyle level.
- **My homes** (*Mes logements*): **Place on the map** (*Placer sur la carte*). Click a spot, then keep the current flat or pick another. The first spot is free. Changing the spot or the flat later is a move with one fee, even if both change. **Move…** (*Déménager…*) does the same.
- On the sheet, the 📍 button on a lifestyle card opens the map on that home.
- Players see only their own homes, plus the homes they were invited to (**Invited to**, *Invité chez*).
- If the campaign has revealed news items, a ticker across the top scrolls the latest ones, and each district lists its news under **In the news** (see [[Campaign Tools]]).

**For the GM**: you see every runner's home. **Invite…** (*Inviter…*) lets other runners see a home. **Remove from the map** takes a home off (the player places it again for free). In the settings you can choose which map is the city map and rename districts.

## See also

- [[Gear and Inventory]]
- [[Character Creation and Advancement]]
- [[Contacts and Social]]
- [[Vehicles and Drones]]
- [[Maps and Vision]]
- [[Campaign Tools]]
