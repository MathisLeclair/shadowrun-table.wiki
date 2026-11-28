# Hosting and Administration

Shadowrun Table is self-hosted. One small Node server, on the GM's own PC or on a rented server, holds one or more **tables**. A table is an independent campaign with its own GM password, players, character sheets, maps, story, uploads and backups. GMs and players only need a browser. This page covers running the server, letting players in, managing several tables from the `/admin` page, backups, and the public demo table.

## Running it on your PC

You need **Node.js 22.18 or later** (24 LTS recommended).

- **Windows**: double-click `app/start.bat`. Each launch installs the dependencies and builds the interface, then starts the server.
- **Any system**, from the `app` folder:
  ```bash
  npm install
  npm run build
  npm start
  ```
- The console prints the addresses. The GM opens `http://localhost:3000`, picks **Gamemaster** (*Maître de jeu*) and logs in with the default password `lazarus`. Change it at once in **Settings → New GM password** (*Réglages → Nouveau mot de passe MJ*).
- Stop the server with **Ctrl+C**. Everything is saved continuously, so stopping never loses the game.

## Letting players in

- **Same Wi-Fi / LAN**: players open `http://<your-LAN-IP>:3000` (for example `http://192.168.1.110:3000`). **Settings → Link for the players** shows the address to send. They type a name, optionally a PIN, and pick a character.
- **Windows firewall**: the first time, Windows may ask whether to allow Node.js. Allow it on **private networks**, otherwise players cannot connect.
- **Playing remotely**: put the server behind a tunnel such as Tailscale, ZeroTier or `cloudflared tunnel --url http://localhost:3000`, and send players the address it gives. Or host it on a server (below).
- Anyone with a table's link can join it as a player. A PIN protects a player's name. GM, PIN and admin logins are rate-limited against password guessing.

## Several tables on one server

- The home page `/` lists the tables (it goes straight to the table when there is only one). Each table lives at `/t/<table>/`.
- Each table is fully separate: its own GM password, players, sheets, maps, uploads and backups. A GM only sees their own table.
- Tables can be hidden from the home page and still be reached through their link.

## The admin page (`/admin`)

The server owner manages tables at `/admin`, with a separate **administrator password**. On a first start it is generated and printed once in the console, unless you set `SR_ADMIN_PASSWORD`. It can be changed from the admin page.

From **Server administration** (*Administration du serveur*) the admin can:

- **New table** (*Nouvelle table*): name, identifier (the address), **Starting content** (*Contenu de départ*), language and GM password, then **Create the table**. The starting content is either **Blank** (*Vierge*, a generic bestiary, no PCs, maps or story) or the **Project Lazarus** campaign pack.
- **Rename**, change the table's language, **Hide from the home page** (*Masquer de l'accueil*, access by link only), **Archive** / **Unarchive**.
- Set a new **GM password** for a table whose GM forgot theirs.
- **Open as GM**: opens the table as GM in a new tab.
- **.zip backup** (*Sauvegarde .zip*): downloads the table (game, uploaded files, documents, imported assets).
- **Restore a table** (*Restaurer une table*): upload a table zip or a game JSON export. **Replace the existing table** overwrites a table with the same identifier; the replaced version is kept as an archive.
- **Delete** a table. A zip is kept under **Archives of deleted or replaced tables**, where it can be downloaded and then restored.

Server-wide panels also live in `/admin`: **Rulebooks** (*Livres de règles*, the PDF library, see [[Campaign Tools]]), the **Map library** (*Bibliothèque de cartes*, see [[Maps and Vision]]: upload map images, rename, tag, browse the history, roll back, **Publish from a table**, reserve publishing to the admin) and the **AI assistant** (*Assistant IA*) settings.

## Backups and saves

Each table is saved continuously to its own folder (`data/tables/<table>/` on a PC).

- **Automatic backups**, per table: one at every start and stop, and one every 15 minutes when something changed (the last 30 are kept). Backups are also taken before an import or a reset, and when the GM asks for one (the last 20 are kept).
- **For the GM**, in **Settings**: **Create a backup** (*Créer une sauvegarde*), **Download the game** (*Télécharger la partie*, a JSON export), **Import a game** (*Importer une partie*), and **Reset from the starting data**.
- **For the admin**: the per-table **.zip backup** and **Restore a table** described above.
- A game state from an older single-table version of the app is moved automatically into a table called "lazarus" at the first start.

## Hosting on a server (Docker)

The app ships with a `Dockerfile` and a `docker-compose.yml`. All game data lives in one bind-mounted `runtime/` folder, so rebuilding or updating the image never touches it. In short:

- Run `docker compose up -d` from the `app` folder. The Docker image starts with no table: create the first one in `/admin`.
- Set `SR_ADMIN_PASSWORD` in an `.env` file next to the compose file. It is applied whenever its value changes, so editing it is also how you recover a forgotten admin password.
- The app speaks plain HTTP. Passwords and game traffic are not encrypted, which is fine for a game between friends. For HTTPS, put it behind a reverse proxy and set `SR_TRUST_PROXY=1` so login limits see the players' real addresses.
- On a server, the GM cannot point the app at a Foundry world on their PC. In **Settings → Foundry VTT — world on the server**, they upload the world as a zip instead (see [[Chummer and Foundry Import]]).
- Updates restart the container. Connected players are disconnected for a few seconds and reconnect on their own, and the state is saved on shutdown.

Useful environment variables:

| Variable | Default | Meaning |
|---|---|---|
| `SR_ADMIN_PASSWORD` | generated and printed once | `/admin` password |
| `SR_RUNTIME_DIR` | `app/data` (image: `/app/runtime`) | where tables and the registry are stored |
| `SR_BOOTSTRAP_TABLE` | `lazarus` (image: `none`) | table created on an empty install |
| `SR_TRUST_PROXY` | off | `1` behind a reverse proxy |
| `SR_MAX_UPLOAD_BYTES` | 1.5 GB | max size of an uploaded zip (Foundry world, table restore) |
| `SR_FOUNDRY_LOCAL_PATHS` | allowed (image: `0`) | `0` = GMs may only read Foundry worlds uploaded to their table |
| `SR_BOOKS_DIR`, `SR_MAPLIB_DIR` | inside the runtime folder | rulebook PDFs and map library |
| `SR_DEMO_TABLE` | none | identifier of a public demo table to create (below) |
| `PORT` | `3000` | port the server listens on |

The full server setup (scripted install, update and rollback, snapshots) is in the developer docs, `docs/deploy.md`.

## The public demo table

A demo table lets anyone try both the GM and player sides without a password.

- **Try it**: the public demo table's link goes in the project README once HTTPS is set up. Pick **Gamemaster** (no password), or type a name and pick one of the four pre-made runners. Open it again in a private window to play both sides at once.
- It comes with a warehouse map, a gang to fight, a Matrix host whose devices open the map's doors, and a short scenario in the **Campaign** tab.
- It is public: everything is visible to other visitors. It is wiped every night, 30 minutes after the last visitor leaves, and at each server restart.
- On a demo table there are no player PINs, a pre-made runner can be shared by several players, and uploads are limited to small images. The GM assistant, rulebooks, Foundry import, game import and backups, and map library browsing are switched off. Table display links work.
- **Running your own**: start the server with `SR_DEMO_TABLE=demo` (PowerShell: `$env:SR_DEMO_TABLE='demo'; npm start`). `SR_DEMO_NAME`, `SR_DEMO_LANG` and `SR_DEMO_RESET_HOUR` (`none` turns the nightly reset off) adjust it. The variable only ever creates a new table: an existing real table with that identifier is left alone. Hide your real tables from the home page so `/` leads straight to the demo.

## See also

- [[Getting Started]]
- [[Interface and Table Displays]]
- [[Chummer and Foundry Import]]
- [[Maps and Vision]]
- [[Campaign Tools]]
