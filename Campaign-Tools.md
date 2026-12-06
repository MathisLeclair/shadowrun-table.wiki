# Campaign Tools

Beyond the dice and the maps, Shadowrun Table helps the GM run a campaign. The **Campaign** (*Campagne*) tab organizes acts, quests, sessions and plot threads, and holds the handouts and in-world news you reveal to players. **Notes** gives everyone a private notebook and the party a shared one. **Rules** (*Règles*) is a searchable PDF viewer for the rulebooks the server owner provides. **Ambience** (*Ambiance*) plays synced music, atmospheres and sound effects. An optional **GM assistant** powered by Claude can draft content for the GM to approve.

## Campaign planning (GM)

![The campaign dashboard: current act, active quests, plot threads, handouts to reveal](images/campaign-dashboard.png)
*The campaign dashboard: current act, active quests, plot threads, handouts to reveal.*

The **Campaign** tab is GM-only. Its sub-tabs:

- **Dashboard** (*Tableau de bord*): the current act, active quests with phase progress, the next session to prepare, handouts still to reveal, and the runners.
- **Quests** (*Quêtes*): quests grouped by act, each with a status (upcoming, active, done, skipped), a summary, a checklist of **phases**, linked NPCs from the Bestiary, linked maps, rewards, GM notes and an optional linked document. The app reminds you to close a quest once all its phases are checked.
- **Sessions** (*Séances*): numbered sessions with a date, a plan and a recap (both in Markdown), marked as played when done.
- **Plot threads** (*Fils narratifs*): narrative threads marked open, dormant, resolved or abandoned, with notes.
- **Documents**: the campaign's Markdown documents (the table's docs folder, including Foundry journals once imported), with a reader and search. Only the GM can see them.
- **Player handouts** (*Dossiers joueurs*): see below.
- **News** (*Actus*): see below.
- **GM notes** (*Notes du MJ*): a private scratchpad.
- **Player recap** (*Récap joueurs*): "the story so far", shown to players.

Story content (campaign text, handouts, names) is written by the GM and is not translated by the app's language switch.

**Quest packs** (*Scénarios prêts à jouer*) import a ready-made run (quests, NPCs, maps, handouts and pictures in one file) or export your own quests: see [[Quest Packs]].

## Storylines

A table can play several campaigns, one after the other, with the same runners: Project Lazarus, then a run from a quest pack, then another. Each is a **storyline** (*trame*). One is played at a time.

- **What belongs to a storyline:** its acts, quests, sessions, plot threads, handouts, news, the relationship board, the GM notes and the player recap.
- **What belongs to the table:** characters (karma, gear, contacts, history), the Bestiary, maps, the shop and Seattle. They carry over from one storyline to the next.

The table's existing campaign is its first storyline. Manage them in **Campaign → Storylines** (*Trames*):

- **Create** (*Créer*) or **Create and play** (*Créer et jouer*) a new, empty storyline.
- Rename it, give it a short summary, mark it **Ongoing** or **Finished** (*En cours* / *Terminée*), reorder the list.
- **Play this storyline** (*Jouer cette trame*) switches to it: the current one is put away exactly as it is, and you can come back to it at any time. Once there are two storylines, a selector next to the **Campaign** title switches too.
- **Delete** (*Supprimer*) removes a storyline that is not being played, with everything in it, after a confirmation.

A quest pack can be imported straight into a new storyline: see [[Quest Packs]].

**For players:** the **Files** (*Dossiers*) tab shows the storyline being played. Below it, **Earlier storylines** (*Trames précédentes*) keeps, folded, what each earlier storyline gave them: handouts, news and its "story so far". Old clues stay available without mixing with the new run's.

## Handouts

The GM writes handouts in Markdown with an optional image (upload or paste a link), previews them as a player would see them, and then reveals them to all players or to chosen players. A handout can be hidden again later.

**For players**: revealed handouts appear in the **Files** (*Dossiers*) tab, along with the player recap and the newsfeed. A badge counts unread items, and new handouts trigger a notification. Matrix searches can also send files found in the Matrix here (see [[The Matrix]]).

## In-world news

After a run the GM can publish news items in four styles: a trid newscast, a shadow BBS rumour, a corporate press release or a tabloid screamsheet. Each has its own look and a default outlet name, which you can rename for each item.

- Fields: headline, Markdown body, style, outlet, district, linked quest or session, downtime day, in-world date, runners named.
- Items are created hidden, then revealed to everyone or to chosen players, like handouts.
- **Public Awareness** (SR5 p. 368-369): the editor shows each runner's Public Awareness and warns softly when an outlet would not plausibly know their name. A **+1 Public Awareness** (*+1 Exposition*) checkbox per runner applies on reveal. Nothing is automatic.
- **Draft with the assistant** (*Rédiger avec l'assistant*) sends a prompt to the GM assistant (if enabled).

**For players**: the **Newsfeed** (*Fil d'actus*) in Files, and a scrolling ticker on the **Seattle** tab that zooms to the item's district (see [[Shop and Lifestyles]]).

## Notes

The **Notes** tab is for everyone:

- **My notes** (*Mes notes*): private pages only you can read. A player can share a private page with the GM, who can read it (not edit it) and comment.
- **Party notes** (*Notes du groupe*): a shared space every player can edit. The GM can read it, and can edit it only if **The GM can edit party notes** is turned on in the settings.
- **For the GM**: **Notes shared by players**, grouped by player. The GM can also keep private notes here.

Features:

- Markdown with a toolbar, and Write / Side by side / Preview modes;
- folders, pinned pages, search;
- <code>&#91;&#91;Note title&#93;&#93;</code> links between pages (a link to a missing page creates it), `@Name` mentions, clickable checklists;
- comments on party pages and shared pages;
- autosave as you type. If two people edit the same party page, others see who is typing, and a real conflict offers to keep your version, take theirs, or copy yours;
- a **Trash** (*Corbeille*): deleted pages can be restored for 7 days.

When the GM downloads the table, players' unshared private notes are left out.

## Rulebooks

The **Rules** (*Règles*) tab and the book viewer let everyone read the SR5 rulebooks inside the app. **The PDFs are not shipped with Shadowrun Table**: the server owner uploads their own copies from the admin page and chooses which tables may read them (see [[Hosting and Administration]]).

- **Search the rules** (*Rechercher dans les règles*) across all books or one book, with "exact phrases". Results jump to the page with your terms highlighted.
- **Common rules** (*Règles courantes*): quick links to frequently used rules.
- **Library** (*Bibliothèque*): the books on the server. Books the table cannot read are greyed out.
- **📖 chips** everywhere in the app (skills, gear, spells, rules, creation steps) open the viewer at the right printed page.
- The viewer is a resizable drawer that you can open over any tab, with page navigation, zoom, a text mode showing the page's extracted text, and a link to open the PDF in a new tab.
- Each book is downloaded once and kept in your browser's cache. **Clear the book cache** (*Vider le cache des livres*) frees the space.

## Ambience, music and sound effects

![The Ambience tab: ambience and music channels, scenes and the sound library](images/ambience.png)
*The Ambience tab: ambience and music channels, scenes and the sound library.*

The **Ambience** tab is for the GM. Players only listen. The first time, a player clicks **Enable sound** once, because browsers block audio until then.

- **Ambience & music** (*Ambiance & musique*): one looping atmosphere and one music track, both synced to everyone, each with its own volume, plus a master volume for the whole table.
- Tracks: built-in generative ambiences (rain and others), a music library, your Foundry playlists after an import, and sound files you upload (mp3, ogg, wav, m4a, webm).
- **Preview privately** (*Écouter en privé*) to listen alone before using **Play for everyone** (*Jouer pour tout le monde*).
- **Scenes** (*Scènes*): one-click presets of ambience + music. A scene can be linked to a map, and with **Auto scene on map change** it plays when that map is shown.
- **Sound effects** (*Bruitages*): a board of effects (gunshots, explosions, doors, alarm, glass, Matrix glitch, spell, heal…) heard by everyone. The **Sounds** (*Sons*) tab in the side dock gives quick access during play. Some effects also play on their own (dice, doors, glitches, Edge).
- **Stop all** (*Tout couper*).

## GM assistant (optional)

The **Assistant** tab in the GM's side dock is a chat with Claude about the campaign, the SR5 rules and the game in progress. It is only for the GM, and the server administrator must turn it on for the table (it is off by default).

**What it can read**: the campaign documents, the campaign (acts, quests, sessions, threads, handouts, news), characters, maps, the Bestiary, the current combat, the game log and the gear catalogue.

**What it can propose**:

- a new map or edits to a map (tiles, doors, rooms, notes, lights);
- a new Bestiary NPC;
- a handout (not revealed) or a news item (hidden);
- new acts, quests, phases, sessions or plot threads, or edits to existing ones, the GM notes or the player recap;
- edits to a campaign document, or a new document.

**The GM stays in control**: every proposal appears as a card with a preview (changes to text are shown as a diff), and nothing changes until the GM clicks **Apply**. **Dismiss** throws it away. The card warns when an edit touches something players can see. The assistant never reveals anything to players, never changes player characters, never deletes, never rolls dice and never posts in the chat. Before a document is changed, the previous version is backed up.

**Cost and access**: the assistant uses the server owner's own access to Anthropic's API, set up by the administrator, and is billed to that account. The administrator sets a monthly spending cap for all tables together, and the dock shows how much has been spent this month. When the cap is reached, the assistant stops answering until the next month. It is not available on the public demo table.

## See also

- [[Getting Started]]
- [[Maps and Vision]]
- [[Combat]]
- [[Hosting and Administration]]
- [[Chummer and Foundry Import]]
- [[Interface and Table Displays]]
