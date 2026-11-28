# Character Creation and Advancement

Shadowrun Table covers a runner's whole career. Players build new characters with an SR5 **Priority** creator that checks the rules as they go, save their work as drafts and send the finished runner to the GM, who approves it into a ready-to-play sheet. Once in play, runners spend karma from the **Advancement** (*Progression*) tab: the app applies the SR5 karma costs and training times, sends requests to the GM if the table wants that, and moves training forward as the GM advances downtime.

The **enemy generator** for NPCs also lives in the creation code, but it is opened from the Bestiary: see [[Combat]].

## The character creator

![The Priority creator: steps on the left, live counters and checks at the top](images/creation-wizard.png)
*The Priority creator: steps on the left, live counters and checks at the top.*

The creator is in the **Creation** (*Création*) tab, open to the GM and to players (when the GM allows it).

It follows the SR5 Priority system (SR5 p. 62-107): you assign the letters A to E to Metatype, Attributes, Magic/Resonance, Skills and Resources (priority table SR5 p. 65), then work through the steps:

- **Concept**: name, portrait, background.
- **Priorities**
- **Metatype**
- **Attributes**
- **Magic / Resonance**: magic type, free spells, adept powers, complex forms.
- **Skills**: skills, skill groups, specializations.
- **Qualities**
- **Gear**: weapons, armor, 'ware, vehicles, lifestyle, priced with the same catalogue and rules as the shop.
- **Contacts & knowledge**
- **Summary**

Each step shows a 📖 chip with its rulebook page, which opens the PDF if your server has it (see [[Campaign Tools]]).

### Live checks

Everything is checked while you build, the same way the server checks it on submission and approval:

- points left over or overspent (attribute, special attribute, skill, skill group points, karma, nuyen);
- creation maximums (attributes by metatype, skill ratings 6, or 7 with Aptitude, Availability 12 for gear);
- options a priority does not allow (a metatype or magic type not offered at that letter);
- magic limits (spells up to Magic × 2, complex forms up to Logic);
- 'ware grades allowed at creation (standard, alpha or used);
- warnings for things you will lose on approval, such as unspent attribute points or nuyen above the 5,000¥ you can keep.

Errors must be fixed before you can send. Warnings (remarks) are only shown.

Gear can include **weapon accessories** and **armor modifications**: you pick the weapon or armor they go on and the mount. They are priced from that item's value and fitted with the shop rules (mount points, armor capacity, no duplicates).

### Drafts

- Your work is saved automatically as a draft ("Draft saved…"). You can keep several drafts and come back to them.
- **Send to the GM** (*Envoyer au MJ*) submits the character. While it waits, you can **Withdraw and edit** (*Retirer et modifier*) to change it.
- If the GM asks for changes, the draft comes back to you with their note, and you can edit and send again.
- Once approved, the character is read-only in the creator and **View my sheet** opens it.

### For the GM: the approval queue

The same tab shows the GM a queue of submitted characters (**To review**, *À valider*) and the history of drafts.

- Open a draft to see its summary, errors and remarks.
- **Approve and create the sheet** (*Valider et créer la fiche*): the sheet is created and assigned to the player. Starting nuyen is rolled at this point when the character asked for it.
- **Ask for changes** (*Demander des changements*), with a note to the player.
- A character with errors can still be approved after a confirmation ("Approve despite errors").
- **Create directly (GM)** (*Créer directement (MJ)*): build a character yourself, as a player character or an NPC, and assign it to a player or to nobody for now.
- Settings: **Players can create and submit characters** opens or closes creation for players, and **Extra starting karma** (*Karma de départ supplémentaire*) adds to the 25 creation karma for a more or less heroic campaign.

## Spending karma

![The Advancement tab: SR5 karma costs per attribute, requests and training in progress](images/advancement.png)
*The Advancement tab: SR5 karma costs per attribute, requests and training in progress.*

The **Advancement** tab is where runners improve after creation. A player sees their character, available karma and karma reserved by pending requests, and sections for attributes, skills and groups, knowledge and languages, qualities, magic and other advances.

What can be bought:

- attributes (one point at a time, up to the metatype maximum);
- active skills, skill groups, specializations, new skills;
- knowledge skills and languages;
- positive qualities, and buying off negative ones;
- spells, adept powers and Power Points, complex forms;
- initiation and submersion, with a metamagic or echo;
- martial arts styles and techniques (chosen in the shop's **Martial arts** section, see [[Shop and Lifestyles]]);
- an "other" manual entry for anything else, flagged as not checked against the catalogue.

### SR5 costs

Karma costs follow SR5 p. 103:

| Advance | Karma |
|---|---|
| Attribute | new rating × 5 |
| Active skill | new rating × 2 (new skill: 2) |
| Skill group | new rating × 5 |
| Knowledge skill | new rating × 1 (new: 1) |
| Specialization | 7 |
| Positive quality | its karma × 2 |
| Remove a negative quality | its karma × 2 |
| Spell | 5 |
| Complex form | 4 |
| Power Point | 5 |
| Initiation / submersion | 10 + grade × 3 |

Group initiation, an ordeal or schooling each lower the initiation cost by 10%. Martial arts follow Run & Gun p. 128: a new style costs its catalogue karma (usually 7) with its first technique included, each further technique 5 karma.

**See the cost and confirm** shows the karma, the training time and, if you want one, the instructor's price before you send.

### Training time and instructors

When training time is on, an approved advance becomes a training job that takes days of downtime. Rough guide shown in the app: ratings 1-4 take a few days, 5-8 weeks, 9+ many weeks. A specialization takes a month, a new martial arts style a month and a further technique two weeks.

An **Instructor** (*Instructeur*) cuts the time (25% by default) for a weekly fee (1,000¥ for attributes, 500¥ for skills, 250¥ for knowledge, 500¥ for others by default; martial arts use the book's instruction costs). You choose which account pays the fee, and it is refunded if the training is cancelled with a refund.

### For the GM: approval and downtime

- **Approval**: in the settings, either **The GM approves every request** (*Le MJ valide chaque demande*) or **Automatic**. Pending requests appear with a badge on the tab; approve or deny them with an optional note to the player.
- **Training time** can be switched off, in which case approved advances apply at once. The instructor time reduction and weekly prices are adjustable.
- **Downtime** (*Temps mort*): advance the calendar by days, weeks or a month, for all runners or some. Training jobs progress and finish on their own. With **Rest and recover** (*Repos et guérison*) ticked, the wounded also heal naturally during those days (SR5 p. 207), and timed effects such as drugs wear off.
- On a single job: **+ days** gives training days without moving the calendar, **Finish now** completes it, and **Interrupt and refund** cancels it.
- **Karma reward**: give karma to several runners at once, with a reason (default "Run reward").
- A GM can also grant an advance directly, which takes effect immediately or starts the training at once.

Players get a notification when a request is approved or denied and when an advancement is gained. Retired runners cannot advance.

## See also

- [[Character Sheets and Dice]]
- [[Shop and Lifestyles]]
- [[Magic]]
- [[Combat]] (enemy generator)
- [[Chummer and Foundry Import]]
