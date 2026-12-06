# Shadowrun Table

**Shadowrun Table** is a real-time, self-hosted virtual tabletop built for **Shadowrun 5th Edition**. The GM runs one
small Node server; players join from any browser — laptop, tablet or phone. Maps, character sheets, dice, the Matrix,
the shop and the soundtrack stay in sync for everyone.

Generic VTTs make you fight the system. SR5 has dice pools, limits, Edge, initiative passes, the Matrix, 'ware grades,
availability tests and a 600-page catalogue — this app knows all of it, so the table spends its time on the run, not on
bookkeeping. When a rule is ambiguous, it does what **Chummer5a** does.

This wiki explains **what the app does and how to use it**, feature by feature, for GMs and players. If you want to
work on the code, read [`AGENTS.md`](https://github.com/MathisLeclair/shadowrun-table/blob/main/AGENTS.md) and the
developer docs in [`docs/`](https://github.com/MathisLeclair/shadowrun-table/tree/main/docs) instead.

![The GM view during a fight: live map with lights and fog, initiative tracker in the dock](images/combat-gm-map-initiative.png)
*The GM view during a fight: live map with lights and fog, initiative tracker in the dock.*

## Start here

- [[Getting Started]] — install, start a session, connect players, pick a language.
- [[Interface and Table Displays]] — the tabs, the dock (chat, dice, initiative), split views, a projector screen.

## Features

| Page | What it covers |
|---|---|
| [[Character Sheets and Dice]] | The SR5 sheet, click-to-roll pools with limits, Edge, automatic modifiers, damage and healing, 3D dice |
| [[Gear and Inventory]] | Weapons and ammo, containers, using gear, medkits, drugs and timed effects |
| [[Combat]] | Bestiary and enemy generator, initiative tracker, attacks, defense and soak, grenades, explosives |
| [[Vehicles and Drones]] | Control modes, Vehicle Tests, mounted weapons, ramming, chases |
| [[Table Displays]] | A shared TV, projector or screen in the table showing the map as the party sees it |
| [[Maps and Vision]] | Live maps, fog of war, line of sight, lights, doors and locks, stealth, the map editor and library |
| [[The Matrix]] | Decker cockpit, programs, marks, Overwatch, agents, hosts and IC, devices on the map |
| [[Magic]] | The Magic tab: traditions, drain, spellcasting and sustaining, spirits, the astral, foci, adept powers |
| [[Character Creation and Advancement]] | The Priority creator with GM approval, karma spending, training and downtime |
| [[Shop and Lifestyles]] | The Chummer catalogue, availability, orders, upgrades, lifestyles, homes and the Seattle map |
| [[Contacts and Social]] | Contacts, fake SINs, opposed social tests and NPC attitudes |
| [[Campaign Tools]] | Storylines, acts, quests, sessions, handouts, notes, rulebook PDFs, ambience and music, the GM assistant |
| [[Quest Packs]] | Ready-made runs in one file: import, export, what a pack holds, packs from your own books |
| [[Chummer and Foundry Import]] | `.chum5` import, export and update; importing a Foundry VTT world |
| [[Hosting and Administration]] | Several tables on one server, the admin panel, backups, Docker, the public demo table |

## Who sees what

Two roles share one table:

- **The GM** (*Maître de jeu*) sees everything: every sheet, the full map, the bestiary, the campaign, hosts and IC,
  and approval queues for creation, purchases and advancement.
- **Players** see their own sheet, what their character can see on the map, the Matrix from their persona's point of
  view, the handouts the GM has revealed, and their own requests.

The server decides what each person receives, so a player can't peek at the GM's secrets from the browser.

## Language

The whole interface is available in **English and French**. Everyone picks their own language with the **FR / EN**
switch in the top bar; the GM sets the table's default. Story content typed by the GM (campaign, handouts, names) is
not translated.
