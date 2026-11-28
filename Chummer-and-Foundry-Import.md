# Chummer and Foundry Import

Shadowrun Table works alongside the two tools many SR5 groups already use. **Chummer5a** character files (`.chum5`) can be imported as new sheets, exported back to Chummer, and re-imported with a preview of what changed. A **Foundry VTT** world (Shadowrun 5e system) can be imported in one go: player characters, NPCs, scenes with their walls and artwork, journals and playlists. Both importers keep what was done in the app since the last sync, so you can go back and forth.

## Chummer5a

### For the GM

- **Import a new character**: in **Characters** (*Personnages*), click **Import a .chum5** (*Importer un .chum5*). It accepts a Chummer5a sheet or a sheet previously exported from the app as JSON (20 MB max). The new sheet opens right away.
- **What comes in**: attributes, skills, qualities, 'ware with grades, gear, weapons with their accessories, armor with its mods, vehicles with their mods, lifestyles, martial arts and techniques, contacts, the character's real name, and portraits. Bags become sub-inventories (see [[Gear and Inventory]]). Each item keeps its book and page, so rulebook references work (see [[Campaign Tools]]).
- **Bonuses**: attribute and initiative bonuses are read from Chummer's own totals, so the numbers match Chummer's instead of being counted twice. Where a rule is ambiguous, the app does what Chummer does.
- **Player permission**: the **Chummer** panel in **Characters** has the switch **Allow players to import from Chummer** (*Autoriser les joueurs à importer depuis Chummer*).
  - On: players update their own sheet from a `.chum5` themselves.
  - Off: each upload from a player becomes a request in that panel. **View changes** shows the difference, then **Approve** (*Valider*) or **Deny** (*Refuser*), optionally with a note.
- **Unlink** (*Délier*), on a sheet's Chummer bar: forgets the linked Chummer file. The next export then generates a brand-new file.

### For players (and the GM, on any sheet)

Every character sheet has a Chummer bar for its owner and the GM. It shows whether the sheet is linked to a Chummer file, when it was last synced, and a **creation** badge if the character is not finalized in Chummer yet.

- **Export to Chummer (.chum5)** (*Exporter vers Chummer (.chum5)*): downloads the sheet in Chummer5a format. If the sheet came from a Chummer file, that original file is updated (karma, nuyen, attributes, skill ratings, condition, gear added or removed in the app), so nothing Chummer knew is lost. Otherwise a new file is generated. A "points to check" list may follow the download.
- After opening an exported file in Chummer, use **Special › Re-apply Improvements** if bonuses of items added in the app look wrong.
- **Update from a .chum5** (*Mettre à jour depuis un .chum5*): pick the edited file. The app shows the difference with the current sheet (general values, attributes, skills, inventory, qualities, contacts…) before anything changes. Then **Apply changes** (*Appliquer les changements*), or **Send to the GM** (*Envoyer au MJ*) when the GM must approve updates. A badge shows a pending request, and whether the last one was approved or denied. **Cancel request** withdraws it.

### How re-imports merge

The last exported or imported file is the reference, so the app can tell what changed on each side:

- Items deleted in the app since the export do not come back.
- Items added in the app since the last sync survive an upload that did not touch them.
- Items the app keeps elsewhere (a commlink in the Matrix section, a SIN bought in the shop) are not duplicated.
- App-only data stays, such as run stamps and the homes attached to lifestyles.

## Foundry VTT

The GM imports a Foundry VTT world from **Settings → Foundry VTT — sync** (*Réglages → Foundry VTT — synchronisation*). It reads Foundry v11+ worlds using the Shadowrun 5e system.

### Choosing the world

- **On the PC that runs Foundry**: the world is detected automatically, or type its path in **Foundry world folder** (*Dossier du monde Foundry*). Foundry can stay open: the app reads a copy of the database.
- **On a hosted server**: the server cannot see your PC, so use **Settings → Foundry VTT — world on the server** (*Foundry VTT — monde sur le serveur*). Click **Upload a Foundry world (.zip)** with a zip of the world folder. You can also add an optional second zip of extra Data folders (music, images) with **Add Data files (.zip, optional)**. The server owner sets the size limit (1.5 GB per zip by default). A GM can only read worlds uploaded to their own table.

### Scan, then import

1. **Scan** (*Analyser*) lists what can be imported and what changed since the last import. For each player character it shows karma, nuyen, attributes, skills and items, the Foundry player who owns it, and "Up to date" when nothing changed.
2. Tick what to bring in:
   - **Player characters** (*Personnages joueurs*)
   - **NPCs → bestiary** (*PNJ → bestiaire*). An NPC already in the bestiary under the same name keeps its description, tactics and folder; its stats are taken from Foundry.
   - **Scenes → maps** (*Scènes → cartes*): each scene becomes a map with its background image, walls, doors and lights (see [[Maps and Vision]]).
   - **Journals** (*Journaux*): written as campaign documents, readable by the GM in **Campaign → Documents** (see [[Campaign Tools]]).
   - **Playlists → audio**: tracks copied for the **Ambience** tab.
3. Choose how player characters are updated:
   - **Merge** (*Fusionner*): only takes what changed in Foundry since the last import. Purchases and training done in the app are kept.
   - **Replace** (*Remplacer*): the Foundry sheet wins (attributes, skills, gear, karma, nuyen). History, notes and player assignments are kept.
4. Optionally, assign each PC to the player with the same name as its Foundry owner (when not already assigned).
5. **Import selection** (*Importer la sélection*). Portraits, scene images and audio files are copied into the table. Copying the music can take a while and shows its progress.

Every imported record remembers where it came from, so a later scan and import updates the same sheet, map or document instead of creating a copy.

### Good to know

- Attribute and initiative bonuses come from Foundry's active effects, without double counting. Item book and page references are kept.
- Lifestyles, weapon accessories and armor mods embedded in Foundry items become the app's own lists.
- Foundry import is switched off on the public demo table.

## See also

- [[Character Sheets and Dice]]
- [[Gear and Inventory]]
- [[Character Creation and Advancement]]
- [[Maps and Vision]]
- [[Campaign Tools]]
- [[Hosting and Administration]]
