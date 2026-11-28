# Contacts and Social

Shadowrun is about who you know and how well you lie. The sheet's **Contacts & SIN** tab shows a runner's contacts as dossiers you can call on, their fake SINs as ID cards that can be checked by a scanner, and the bank accounts tied to those identities. For talking NPCs into things, the **Social test** (*Test social*) dialog runs a full opposed social test: the player sets up the attempt, the GM confirms the NPC's attitude and side, and the app rolls both sides with the SR5 Social Modifiers table.

## Contacts

Each contact is a dossier card with its portrait (taken from the NPC sheet if there is one), a **Connection** gauge (1-12) and a **Loyalty** gauge (1-6). Each gauge shows the SR5 table text for its rating (SR5 p. 387-389). The owner can keep inline notes on the card.

**Contact** (*Contacter*) opens the dossier full size with:

- the **Usual fee** (*Tarif habituel*): Connection × 100¥ for information, × 1,000¥ for goods, minus 10% per Loyalty point;
- the Favor Rating table, showing which favors the contact accepts at this Loyalty;
- the rolls below.

### Contact rolls

- **Reach** (*Joindre*): 2D6 against the contact's Connection, to see whether you can get hold of them.
- **Negotiate** (*Négocier*): the runner's Negotiation + Charisma [Social], with their modifiers and Edge, plus dice equal to Loyalty. You can also buy extra dice with a bribe (100¥ × (7 − Loyalty) each). The cost is shown but not charged automatically.
- **Legwork** (*Enquête*): the contact's Connection + Charisma [Social] for one hour of the extended test. The GM keeps the running total of hits.
- **Networking** (*Réseau*): the contact's Etiquette + Charisma + Connection [Social] against the Connection of the person you want to meet. A success arranges a meeting.

Legwork and Networking roll the contact's own stats, so they need the contact to have a sheet: an NPC or Bestiary template **with the same name**. The GM creates it. A contact with a sheet can also search the shop for gear on the runner's behalf (see [[Shop and Lifestyles]]).

**For the GM**: you can roll any contact roll in secret.

## Fake SINs

Each SIN is drawn as an ID card with its rating, the matching SR5 fake SIN description, its licenses (a license can have its own rating, e.g. "Driver's License (4)"), and a **Burned** (*Grillé*) stamp when it is burned.

**Present / check** (*Présenter / contrôler*) opens the card large with a verification panel (SR5 p. 364):

- choose the verification system's rating (1-6) and whether the SIN itself or one of its licenses is checked;
- the panel shows the odds before you roll;
- the system rolls Device Rating × 2 dice against the SIN's or license's rating. Below the rating the identity passes. Equal is an odd result. Above it, the SIN is **burned**.
- A burned SIN fails every check automatically. A **Real SIN** (*Vrai SIN*) always passes.
- Edge cannot be used on a SIN check.

**For the GM**:

- Run a check in secret: the result is reported, but the SIN is not burned automatically, so you decide.
- **Burn** (*Griller*) or **Restore** (*Restaurer*) a SIN by hand from its card.
- Mark a SIN as real, or set its bank name, in the sheet editor.

## Bank accounts

Every nuyen movement goes through an account: one of the runner's SINs, or **Credsticks** (*Créditubes*), certified credsticks that leave no trail (SR5 p. 39).

- Each SIN card has a **Statement** (*Relevé*): a printable bank statement of the payments made with that identity (date, description, debit, credit). The credsticks are shown as a receipt.
- **Make default** (*Définir par défaut*) picks the account used when you do not choose one.
- Purchases, resales, rent, moves and instructor fees let you pick the paying account.
- When a SIN burns, its account is frozen: it can no longer pay, is greyed out in every "pay with" picker, and an alarm plays for its owner. An order waiting for the GM that was to be paid by that SIN falls back to the default account, with a note.
- There is still one nuyen balance per character, as in Chummer. Accounts are a record of which identity paid; there is no transfer between accounts.
- Only the owner and the GM see a runner's history and accounts.

## Opposed social tests

The **Social test** dialog handles Con, Etiquette, Impersonation, Intimidation, Leadership, Negotiation, Performance and Judge Intentions as opposed tests (SR5 p. 139-141, 152). Open it from:

- the 💬 button next to a social skill on the sheet, or next to Judge Intentions;
- **Social test** in a token's menu on the map;
- an NPC sheet's attitude panel (GM).

| Test | Speaker | Target |
|---|---|---|
| Con | Con + CHA [Social] | Con + CHA [Social] |
| Etiquette | Etiquette + CHA [Social] | Perception + CHA [Social] |
| Impersonation | Impersonation + CHA [Social] | Perception + INT [Mental] |
| Intimidation | Intimidation + CHA [Social] | CHA + WIL |
| Leadership | Leadership + CHA [Social] | Leadership + WIL [Social] |
| Negotiation | Negotiation + CHA [Social] | Negotiation + CHA [Social] |
| Performance | Performance + CHA [Social] | CHA + WIL |
| Judge Intentions | CHA + INT | WIL + CHA |

Net hits are the speaker's hits minus the target's. A tie means no net hits, so the speaker fails. Wound modifiers apply to both sides.

### For players

Choose the speaker, the target (a visible character), the test, what you want, and the desired result. Then tick your own rows of the Social Modifiers table, your gear and quality modifiers, a specialization or Push the Limit. A live preview shows the pool and limit. **Ask the GM** (*Demander au MJ*) sends it. The dialog then follows the test (waiting, withdraw, result). You see your roll, the summary and the net hits. The NPC's roll and attitude stay hidden.

### For the GM: the prompt

A waiting test opens a prompt with the speaker, target, intent and the player's choices. You:

- confirm the NPC's **attitude** (Friendly to Enemy). The stored attitude is preselected, and **Remember** (*Mémoriser*) saves your choice for this character;
- adjust the desired result and every row, including the target-side rows the player cannot claim;
- add a **crowd**: when the speaker addresses a crowd, its leader opposes with +2 dice and + the number of supporters to the limit (SR5 p. 139);
- add a target modifier;
- **Roll both sides** (*Lancer les deux camps*), **Later** (*Plus tard*), or **Drop** (*Relâcher*).

The GM can also start a test directly, including against "someone else" with a typed dice pool and limit. The NPC's roll is secret.

### Social Modifiers table (SR5 p. 140)

The dialog lists the table's rows for the chosen test: the NPC's attitude (Friendly +2 … Enemy −4), the desired result (Advantageous +1 … Disastrous −4), known Street Cred of either side, ace in the hole, romantic attraction, intoxication, and the per-skill rows (Con evidence, Etiquette attire, Intimidation weapons or outnumbering, Leadership rank, Negotiation bargaining chip…). Values are checked against the table, and Street Cred is read from the sheets. The table is not used for Judge Intentions.

Street Cred is added to the **dice pool**, following the table on p. 140. Notoriety is shown but not applied, and is left to the GM.

### NPC attitudes

Each NPC has an attitude toward the party, and optionally a different one toward each runner. The GM sets them from the NPC sheet's attitude panel. An NPC with no attitude set is Neutral.

### Etiquette outcomes and blunders (SR5 p. 141)

- **3+ net hits** on Etiquette: the NPC's attitude toward that runner moves up one step automatically.
- **Glitch**: a social blunder, −2 dice on that runner's next social test.
- **Critical glitch**: the GM gets a button on the result to move the attitude one step toward Enemy (GM's call).
- Using Edge's Second Chance on either roll updates the net hits and the attitude change. A glitch stays.

### Qualities and powers

Kinesics adds to the target's resistance, and Guts adds to the resistance against Intimidation. Social modifiers from qualities and gear (First Impression, Tailored Pheromones, Trustworthy, Uncouth, outfits) apply through the normal roll. Not applied: Notoriety, Control Thoughts / Emotions, and disguise thresholds for Impersonation.

## See also

- [[Character Sheets and Dice]]
- [[Shop and Lifestyles]]
- [[Combat]]
- [[Maps and Vision]]
- [[Magic]]
