# Table Displays

Playing in person? A **table display** puts the shared scene on a big screen — a TV on the wall, a projector, or a
monitor laid flat in the middle of the table — the way the players see it. The GM keeps the full view on their laptop,
the players keep their phones or tablets for their sheet, dice and Matrix cockpit, and everyone looks up at the same map.

![A table display: the map as the party sees it, the latest public rolls beside it, the initiative strip along the bottom](images/display-split.png)
*A table display: the map as the party sees it, the latest public rolls beside it, the initiative strip along the bottom.*

A display is just a web page. Any device with a browser can drive the screen: a smart TV's browser, a mini-PC or a
laptop plugged in over HDMI. It doesn't need an account, a password or a character.

## Typical setups

| Setup | What to do |
|---|---|
| **TV or monitor on the wall** | One display link, **Vision: The whole party**, main pane **Map**. Add **Public rolls** or **Initiative** as a second pane if the screen is wide. |
| **Projector** | Same as the TV. Turn on **Blank screen** while you set up a reveal, so the room doesn't see the map you're preparing. |
| **Screen laid flat in the table** | Use **Map rotation** (90°, 180° or 270°) so the map faces the right way for the people around it. |
| **Several screens** | Create one link per screen (up to 8 per table), each with its own settings — for example the map on the TV and the initiative order on a small tablet by the GM. |
| **A player's point of view** | Set **Vision** to one character: the screen shows only what that runner sees, for a dramatic infiltration or a split party. |

## Setting up a screen (GM)

![Settings → Table displays: the link to open on the shared screen and its settings](images/display-settings.png)
*Settings → Table displays: the link to open on the shared screen and its settings.*

1. Open **Settings** (*Réglages*) and scroll to **Table displays** (*Écrans de table*).
2. Click **+ Display link** (*+ Lien d'écran*). A new display appears, with its link.
3. Get the link onto the shared screen: **Copy** it and paste it in the screen's browser, or click **Open** if the
   screen is a second monitor on your own computer. On the same Wi-Fi, use the address the server console prints
   instead of `localhost`, as for players (see [[Getting Started]]).
4. On the screen, click **Full screen** (it shows when the mouse moves). The page keeps the screen awake by itself.
5. Back in **Settings**, the display's badge switches from **offline** to **connected**.

Every setting below applies to the screen immediately — nobody has to touch the screen again.

## What a display shows

The display sees the table **exactly like a player without a character**: nothing the GM keeps hidden ever reaches it.
No hidden tokens or hidden NPCs in the initiative, no GM notes or GM-only areas, no NPC stats, no whispers, no secret
rolls, no other maps. The map is always the one **shown to players**.

It is **read-only**: no one can move a token, open a door or roll from it, even with a keyboard and mouse plugged in.

### Settings

| Setting | What it does |
|---|---|
| **Name** | A label for you (« Display 1 » by default), e.g. « TV » or « Table ». |
| **Vision** | **The whole party** (*Toute l'équipe*): the fog of war lifts wherever any runner can see or has explored. Or pick one character: only their sight, as their player sees it. If the map has fog of war off, the screen shows the whole map either way. |
| **Main pane** | What fills the screen: **Map**, **Initiative**, **Handout** or **Public rolls**. |
| **Second pane** | Optional: a second view **side by side** or **stacked** with the first, and the **Size of the main pane**. |
| **Map rotation** | 0°, 90°, 180° or 270°, for a screen laid flat in the table. |
| **Handout on screen** (*Document à l'écran*) | Shows a handout full screen (or in its pane). Only handouts already revealed to every player are offered. |
| **Blank screen** (*Écran noir*) | Turns the screen black, e.g. while you prepare a reveal. Turn it off for the big moment. |
| **Initiative strip** (*Bandeau d'initiative*) | The initiative order along the bottom while a combat runs, the acting character highlighted. |
| **Sound** | This screen plays the ambience, music and sound effects. Off by default: your laptop or the players' devices may already play them. |

The table's announcement banner (*Settings → Announcement banner*, e.g. « 10-minute break ») also shows on every display.

![During a fight, the initiative strip runs along the bottom of the display](images/display-map-initiative.png)
*During a fight, the initiative strip runs along the bottom of the display.*

### « Look here »

On the live map, **right-click** a cell and choose **Show on the table displays** (*Montrer sur les écrans de table*): every
display centres on that spot. Handy when the action moves across a big map.

## Keeping the link safe

The link **is** the key: there's no password on the shared screen, and anyone who has it sees the table as a player
without a character would (never the GM's secrets). So:

- Don't post a display link in a public channel.
- **New link** (*Nouveau lien*) replaces the address: the old one stops working at once, and any screen still using it
  shows « This display link is no longer valid ». Open the new link on your screen.
- **Delete** removes the display and disconnects its screen.

Opening a display link in a browser where someone is logged in doesn't log them out: the display lives only in that tab.

## Good to know

- Displays survive a GM reset and a game import: you don't have to set the screens up again.
- They don't count as connected players and don't get the player-only notifications.
- They work on the public demo table too.

## See also

- [[Maps and Vision]] — fog of war, line of sight and the map shown to players.
- [[Combat]] — the initiative tracker that feeds the initiative strip.
- [[Campaign Tools]] — handouts and the ambience shown or played on the display.
- [[Interface and Table Displays]] — the rest of the interface: tabs, dock, split views, pop-out windows.
