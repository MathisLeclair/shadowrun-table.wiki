# Quest Packs

A **quest pack** is a whole scenario in one file (`<name>.quest.json`): its acts and quests, their NPCs, maps, handouts, plot threads, news, documents and pictures. Import one and the run is ready to play: quests in the **Campaign** tab, NPCs in the **Bestiary**, maps in **Maps**, handouts waiting to be revealed. Export your own quests to keep a copy, move them to another table or share a scenario you wrote.

Quest packs are GM-only. They live in **Campaign → Quest packs** (*Scénarios prêts à jouer*).

## The Quest packs screen

- **Ready-made runs** (*Runs prêts à jouer*): packs that ship with the app (for example *Stolen Cargo*, in English and French).
- **Your packs** (*Vos scénarios*): packs from the server's own `quests` folder, sorted by folder (one per book). This is where packs built from your rulebooks appear (see [Packs from your own books](#packs-from-your-own-books)). They are for your table only: never share them.
- **Import a pack file…** (*Importer un fichier de scénario…*): any `.quest.json` exported from this app.
- **Export** (*Exporter*): turn quests of this table into a pack.

Each card shows the pack's kind (**Run** or **Campaign**), its summary, players, rewards, source, license and tags, and what it holds: acts, quests, NPCs, handouts, maps, documents and images. A warning appears when the pack is written in a language other than the table's.

## Importing a pack

Pick a pack and **Import** (*Importer*). **Storyline** (*Trame*) chooses where it goes:

- **The storyline being played**, or
- **A new storyline** named after the pack, played at once (see [[Campaign Tools#storylines]]). Your current campaign is put away as it is; the characters, Bestiary and maps carry over. This is the way to start a new run after a finished campaign.

Into the storyline being played, for a run, **Add the quests to** (*Ajouter les quêtes à*) lets you choose:

- **The pack's own act(s) (new)** (*Le ou les actes du scénario (nouveaux)*), or
- one of your existing acts, to slot the run into your campaign.

A campaign pack arrives whole: its acts are added after yours, in their order.

What happens on import:

- **Quests** start *upcoming*, with their phases, summary, rewards, GM notes and linked NPCs and maps.
- **NPCs** become Bestiary templates, in a folder named after the pack. NPCs placed on a map arrive as tokens on it.
- **Maps** are added as they were drawn: walls, doors and their locks, lights, regions. If the table has no active map yet, the pack's first map becomes the active one.
- **Handouts and news** are hidden: nothing reaches the players until you reveal it.
- **Pictures** (handout images, portraits, map backgrounds) are copied into the table's uploads, and the pack's links now point to those copies.
- **Documents** go to the campaign's documents folder.

Everything gets new ids, so importing the same pack twice gives two separate copies, and nothing already on the table is changed.

## Exporting your quests

Choose what goes in the pack:

- **Export as a run** (*Exporter en run*): the quests you tick, plus the handouts and plot threads you tick with them.
- **Export as a campaign** (*Exporter en campagne*): **The whole campaign** (*Toute la campagne*) or **Chosen acts** (*Actes choisis*). Every act and quest in its order, every handout and plot thread, and the news items of those quests.

Then fill in the card: title (empty: the quest's or campaign's name), summary, players, rewards, author, source, license, tags. **Export** downloads the `.quest.json` file.

What the pack takes along:

- the NPCs the quests link to (Bestiary templates and NPC characters), and the NPCs standing on their maps;
- the maps the quests link to, without the fog of war already explored and without links to this table's homes, vehicles, map library or Foundry world;
- the campaign document each quest links to;
- every picture of this table they show (portraits, handout images, map backgrounds, images in Markdown), embedded in the file.

What stays on the table: player characters, sessions, notes, the player recap, what has been revealed to whom (handouts and news are exported hidden).

Share only what you wrote yourself, or what its license lets you share.

## Inside a pack file

A pack is one JSON file, readable in any text editor:

| Part | What it holds |
|---|---|
| `meta` | kind (`run` or `campaign`), title, summary, players, rewards, author, source, license, tags, language |
| `acts`, `quests` | the acts, and each quest with its phases, summary, rewards, GM notes, linked NPCs and maps |
| `handouts`, `threads`, `news` | handouts, plot threads, news items |
| `templates`, `actors` | NPCs: Bestiary templates, and NPC characters (map tokens) |
| `maps` | full maps: tiles, walls, doors and locks, lights, regions, tokens |
| `docs` | campaign documents (file name and Markdown text) |
| `files` | the pictures, as base64 text |

Pictures are **inside the file**: each entry of `files` holds one image under a key such as `/pack-files/zoo-map.png`, and the handouts, portraits and maps refer to that key. On import, the server writes each picture to the table's uploads and swaps the key for the real address. One file is all you need to carry around.

Limits per pack: 20 acts, 50 quests, 200 handouts, 200 NPC templates, 200 NPC characters, 30 maps, 50 documents, and 150 MB of pictures.

## Packs from your own books

If the server's rulebook library holds Catalyst adventures you own, the server owner can turn them into packs, locally, with no AI: one quest per adventure, a phase per scene, the read-aloud boxes as hidden handouts, the SR5 stat blocks as Bestiary NPCs with their gear, and a book-and-page reference (📖) on every text. A book of linked adventures becomes one campaign pack.

The text of a book can't give its maps or handout pictures. Those can be added by hand once, in an *extras* file next to the book's source: handouts with a picture (a PDF page saved as an image, for example), and tile maps drawn for the table, with their doors, locks, regions and lights. They are merged into the pack on every build.

These packs land in the server's `quests` folder and show under **Your packs**. They contain the book's text: they are for your table only, never share them. The step-by-step guide is `app/quests/README.md` in the repository; for the details of the format, see `docs/modules/quest-packs.md`.

## See also

- [[Campaign Tools]]: acts, quests, handouts and news once imported.
- [[Maps and Vision]]: the maps a pack brings.
- [[Hosting and Administration]]: the server's folders, and copying packs to a hosted server.
