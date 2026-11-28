# Interface and Table Displays

Shadowrun Table runs in the browser for everyone: the GM on a laptop, players on a laptop, tablet or phone. This page covers the parts of the screen that are not tied to one feature: the tabs along the top, the dock on the right with the log, dice and initiative, showing several tabs at once, the French/English switch, the GM's **Settings** (*Réglages*), and table displays for a TV or projector at an in-person game.

## Logging in

- Open the table's link. The GM picks **Gamemaster** (*Maître de jeu*) and types the GM password.
- A player types their name (**Your name** / *Ton nom*), optionally a **PIN code** that protects the name so nobody else can log in as them, and picks their character. Players with no character yet wait until the GM assigns them one.
- When a server hosts several tables, the home page lists them (**Choose your table** / *Choisis ta table*). **← Change table** goes back to the list.
- **Log out** (*Se déconnecter*) is in the top bar.

## Tabs

![The GM screen: main tabs on top, map toolbar, the dock on the right with the log and the dice roller](images/map-gm-view.png)
*The GM screen: main tabs on top, map toolbar, the dock on the right with the log and the dice roller.*

The top bar shows the tabs your role can use. Some appear only when relevant (a badge counts what is waiting for the GM).

| Tab | Who | What |
|---|---|---|
| **Map** (*Carte*) | everyone | live map, see [[Maps and Vision]] |
| **My sheet** (*Ma fiche*) / **Characters** (*Personnages*) | player / GM | character sheets, see [[Character Sheets and Dice]] |
| **Bestiary** (*Bestiaire*) | GM | NPC templates, see [[Combat]] |
| **Maps** (*Cartes*) | GM | map list and editor |
| **Seattle** | GM, players once the city map exists | city map and homes, see [[Shop and Lifestyles]] |
| **Matrix** (*Matrice*) | everyone | see [[The Matrix]] |
| **Magic** (*Magie*) | GM, awakened characters | see [[Magic]] |
| **Creation** (*Création*) | everyone | see [[Character Creation and Advancement]] |
| **Shop** (*Boutique*) | everyone | see [[Shop and Lifestyles]] |
| **Advancement** (*Progression*) | everyone | karma spending and training |
| **Notes**, **Rules** (*Règles*) | everyone | notes and rulebook pages, see [[Campaign Tools]] |
| **Ambience** (*Ambiance*), **Campaign** (*Campagne*) | GM | music and story, see [[Campaign Tools]] |
| **Files** (*Dossiers*) | players | handouts the GM revealed |
| **Settings** (*Réglages*) | GM | table settings, below |

## The dock

The right-hand dock stays visible next to any tab. It can be hidden (**Hide the panel** / *Masquer le panneau*), and its width changes by dragging its left edge (double-click resets it).

- **Log & dice** (*Journal & dés*): the shared log of chat, rolls and events, with the dice roller.
  - Type a message to chat with everyone. `/w name message` whispers to one person; whispers to the GM are also offered from the **Recipient** list. `/r 12` rolls 12 dice.
  - The **Dice roller** (*Lanceur de dés*) sets a pool and a limit, and can use Edge: **Push the Limit** before the roll, **2nd Chance** (*2ᵉ chance*) after it to reroll the dice without hits.
  - **Secret**: a roll visible to the GM only.
  - **Speak as** (*Parler en tant que*): the GM, or a player for their own character, can post as a character or NPC.
  - Players never see GM-only lines or whispers not meant for them. The GM can delete an entry or clear the log.
- **Initiative**: the initiative tracker, with a dot on the tab while a combat is running. See [[Combat]].
- **Sounds** (*Sons*, GM): quick sound effects. **Assistant** (GM): the optional GM assistant, where the server has it set up.

## Several tabs at once

Useful for a decker who wants the Matrix next to the map, or a sheet next to the combat tracker.

- **Split view** (*Vue partagée*): the ◫ button in the top bar, Ctrl/Cmd+click or middle-click on a tab, or right-click a tab → **Open in split view**. Drag the divider (double-click for 50/50). The second pane's bar lets you pick its tab, swap the panes, put them **Side by side** or stacked, float the pane, pop it out or close it.
- **Floating panels**: right-click a tab → **Open as floating panel** (*Ouvrir en panneau flottant*). Drag it by its title bar, resize it from the corner, click it to bring it to the front.
- **Pop-out windows**: right-click a tab → **Pop out to a new window** (*Détacher dans une nouvelle fenêtre*), or the ⧉ button in a pane bar or the dock header. It is a real browser window you can move to another screen, and it stays live on its own. Dock tabs can be popped out too. Music plays from the main window only.
- A tab is shown only once per window: opening it somewhere else moves it.
- The layout is remembered per table in your browser. On narrow screens (phones) only the main pane is shown; the saved layout comes back on a wide screen.

## Language: French or English

The whole interface is available in French and English, and each person picks their own.

- The **FR / EN** switch is in the top bar, and also on the login screen, the table picker and the `/admin` page.
- The GM sets the table's default in **Settings → Table language** (*Langue de la table*). Players who never picked a language follow it.
- Story content is not translated: campaign documents, quests, handouts, names and text typed by the GM, chat, and imported content stay as written.
- Gear names come in both languages from the catalogue.
- **Settings → Translations** (*Traductions*) counts the interface texts that have no French translation yet, with **Copy as JSON** to report them.

## Settings (GM)

The **Settings** tab gathers the table-wide options:

- **Campaign name** (*Nom de la campagne*), also the table's name on the home page.
- **Table language**, and **New GM password** (*Nouveau mot de passe MJ*). The default password of a fresh installation must be changed.
- **Link for the players** (*Lien pour les joueurs*): the address to send them. On the same Wi-Fi, replace "localhost" with the IP address shown in the server console.
- **Announcement banner** (*Bandeau d'annonce*): a line of text shown on every screen ("10-minute break"), until you clear it.
- Game data: **Download the game**, **Import a game**, **Create a backup**, **Reset from the starting data**, **Clear the log**. See [[Hosting and Administration]].
- **Players** (*Joueurs*): who has joined, online or offline; assign or remove characters; **Clear PIN** for a player who forgot theirs (they are notified, since without a PIN anyone can log in under that name); delete a player.
- **Table displays**, below; the Foundry VTT panels, see [[Chummer and Foundry Import]].

## Table displays (TV, projector, screen in the table)

For in-person games, a shared screen can show the scene the way the players see it. The GM keeps the full view on their laptop and players keep their own devices for sheets and dice.

- In **Settings → Table displays** (*Écrans de table*), click **+ Display link** (*+ Lien d'écran*). Use **Copy** or **Open**, and open the link on the shared screen. There is nothing to log in on that screen: the link is the key. A badge shows whether the screen is connected. Up to 8 links per table.
- The display shows only what a player could see: no hidden tokens, GM notes, NPC stats, whispers or GM-only rolls. It cannot act on anything.
- **Vision**: **The whole party** (*Toute l'équipe*, every PC's sight and explored areas) or one character's point of view.
- **Main pane** and **Second pane**: what the screen shows, from the map, the initiative order, a handout and the latest public rolls, side by side or stacked, with the size of the main pane.
- **Map rotation** (0/90/180/270°) for a screen lying flat in the table.
- **Blank screen** (*Écran noir*) while you prepare a reveal.
- **Initiative strip** (*Bandeau d'initiative*) along the bottom while a combat runs.
- **Handout on screen** (*Document à l'écran*): only handouts revealed to every player.
- **Sound**: this screen plays the ambience and sound effects (off by default).
- On the map, right-click a cell → **Show on the table displays** to centre the screens on that spot.
- **New link** (*Nouveau lien*) replaces the address (the old one stops working at once). **Delete** disconnects the screen. A dead link shows "This display link is no longer valid".
- The display page is full screen, keeps the screen awake, and shows a **Full screen** button when the mouse moves. The table's announcement banner shows on it too.

## See also

- [[Getting Started]]
- [[Maps and Vision]]
- [[Character Sheets and Dice]]
- [[Combat]]
- [[Campaign Tools]]
- [[Hosting and Administration]]
