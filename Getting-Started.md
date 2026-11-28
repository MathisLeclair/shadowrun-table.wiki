# Getting Started

This page gets a table running and everyone connected. For servers, Docker and several tables, see
[[Hosting and Administration]].

## 1. Start the server

You need **Node.js 22.18 or newer** (24 LTS recommended).

- **On Windows:** double-click `app/start.bat`. Each launch installs the dependencies and builds the interface.
- **Anywhere else:**

  ```bash
  cd app
  npm install
  npm run build
  npm start
  ```

The console prints the addresses to use. The first time, Windows may ask whether Node.js can go through the firewall:
allow it on **private networks**, or players won't be able to connect.

Stop the server with **Ctrl+C**. Everything is saved continuously, with an automatic backup every 15 minutes; the GM
can also make one at any time from **Settings** (*Réglages*).

## 2. Connect

![The login screen: join as a player or as the GM](images/login.png)
*The login screen: join as a player or as the GM.*

| Who | Where | How |
|---|---|---|
| GM | `http://localhost:3000` | Pick **Gamemaster** (*Maître de jeu*) and type the GM password (`lazarus` on a fresh install — change it in **Settings**) |
| Players | `http://<the GM's LAN address>:3000`, e.g. `http://192.168.1.110:3000` | Type a name, optionally a PIN, and pick a character |
| Admin | `http://localhost:3000/admin` | The admin password is printed once in the console at first start |

**Playing remotely** (not on the same network)? Put the server behind a tunnel such as Tailscale, ZeroTier or
`cloudflared tunnel --url http://localhost:3000` and send players the address it gives — or deploy it on a server
(see [[Hosting and Administration]]).

## 3. Give players a character

Three ways, all reached from the GM's **Characters** (*Personnages*) tab or the **Creation** (*Création*) tab:

- **Players build their own** in the Priority creator; the GM approves the draft and it becomes a ready sheet
  ([[Character Creation and Advancement]]).
- **Import a Chummer5a file** (`.chum5`) ([[Chummer and Foundry Import]]).
- **Import from a Foundry VTT world** ([[Chummer and Foundry Import]]).

## 4. Find your way around

The top bar holds the main tabs; the right-hand **dock** holds the log and dice, the initiative tracker and (for the GM)
quick sounds and the assistant. Tabs differ by role:

| Tab | GM | Players |
|---|---|---|
| **Map** (*Carte*) | The live map, everything visible | What their character sees; move their token |
| **My sheet** (*Ma fiche*) | — | Their character sheet |
| **Characters** (*Personnages*) | Every sheet, rewards, imports | — |
| **Bestiary** (*Bestiaire*) | NPC templates, enemy generator | — |
| **Maps** (*Cartes*) | Map list, editor and library | — |
| **Seattle** | The city map, homes, districts | Shown once the GM has set up the city map |
| **Matrix** (*Matrice*) | Every persona, hosts, IC | The decker cockpit |
| **Magic** (*Magie*) | Overview of every awakened character | Shown for awakened characters |
| **Creation** (*Création*) | Approval queue | The Priority creator |
| **Shop** (*Boutique*) | Order approval, shop rules | Buy and sell gear |
| **Advancement** (*Progression*) | Approve training, run downtime | Spend karma |
| **Notes** | Private and party notes | Private and party notes |
| **Rules** (*Règles*) | Rulebook PDFs, search | Rulebook PDFs, search |
| **Ambience** (*Ambiance*) | Music, ambiences, scenes | — |
| **Campaign** (*Campagne*) | Acts, quests, sessions, handouts, documents | — |
| **Files** (*Dossiers*) | — | Handouts the GM has revealed |
| **Settings** (*Réglages*) | Passwords, language, backups, imports | — |

More on the layout: [[Interface and Table Displays]].

## 5. Pick a language

Click **FR / EN** in the top bar (also on the login screen). The GM sets the table's default in **Settings → Table
language**; players who never chose follow it.

## Try it first

The project can run a **public demo table**: no password, a warehouse map, a gang to fight, a Matrix host whose devices
open the map's doors and a short scenario in **Campaign**. Open it again in a private window to play both sides at once.
See [[Hosting and Administration]] to run one yourself.
