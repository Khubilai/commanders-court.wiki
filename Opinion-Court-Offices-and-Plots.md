# Opinion, Court Offices & Plots

Every minion in your Court evaluates you dynamically on a scale from **`-100` to `+100`**, and you can inspect the exact itemized math for any minion by clicking them in the Court roster.

---

## The 8 Opinion Factors

A minion's Opinion of the Commander is the sum of 8 live categories (clamped to `-100..+100`):

1. **Tribal Kinship**:
   - Shared creature species subtype (e.g., both *Goblin*, *Vampire*, *Squirrel*, *Elf*): **`+16`**.
   - Shared vocation subtype (*Warrior, Wizard, Rogue, Knight, Noble, Shaman, Scout, Soldier, Druid, Cleric, Ally*): **`+8`** (if no species subtype already matched).
2. **Mana Identity Harmony**:
   - All of the minion's non-colorless mana colors appear in the Commander's color identity: **`+8`**.
   - Zero shared colors (an off-color splash): **`-10`**.
3. **Permanent Trait Chemistry**:
   - Every permanent trait on the minion judges every permanent trait on the Commander:
     - **Same trait** (e.g., two *Chaotic* cards `+22`, two *Swarm-Bonded* `+26`, vs. two *Ambitious* rivals `-24` or two *Arrogant* divas `-22`).
     - **Cross-trait Likes & Dislikes** (e.g., *Honest* loves *Loyal* `+18` and despises *Scheming* `-28`; *Pacifist* clashes with *Bloodthirsty* `-30`).
4. **Commander General & Temporary Modifiers**:
   - Every permanent trait (e.g., *Generous* `+10`, *Sadistic* `-12`) and temporary trait (e.g., *Main Character Aura* `+16`, *Asking "Pay the 1?"* `-18`) on the Commander applies its general opinion modifier to every minion.
5. **Minion's Own Temporary Mood**:
   - Certain temporary traits on a minion directly shift how they feel about you:
     - *Drunk on Treasure*: **`+14`**
     - *Unbothered & Vibing*: **`+12`**
     - *Goaded*: **`-10`**
     - *Carrying the Mana Base* (Overworked): **`-14`**
     - *3/3 Elk*: **`-16`**
     - *Skullclamped*: **`-22`**
6. **Court Office Role**:
   - *Right-Hand Lieutenant*: **`+22`**
   - *Court Jester*: **`+15`** normally, or **`-24`** if the minion is *Arrogant*, *Stoic*, *Pious*, or *Ambitious*!
   - *Designated Skullclamp Volunteer*: **`-32`**
7. **Decaying Memories**:
   - Event rulings and direct interactions leave labeled memories (e.g., *"Gifted me the Sol Ring! +26 (6t)"*) that tick down by 1 turn each round.
8. **Commander Authority**:
   - `≥ 85` Authority: **`+8`**.
   - `≤ 25` Authority: **`-14`**.

### Opinion Mood Labels

| Opinion Score | Mood Label | Gameplay Significance |
| :---: | :--- | :--- |
| **+70 to +100** | **Devoted Fanatic** | Eligible for spontaneous espresso gifts (`≥ +60`). |
| **+35 to +69** | **Loyal Ally** | Helps lift average opinion toward the `+45` Victory threshold. |
| **+10 to +34** | **Cordial** | Generally supportive. |
| **-14 to +9** | **Ambivalent** | Fence-sitter. |
| **-44 to -15** | **Grumbling** | At **`≤ -35`**, can start hatching **Rebel Plots**! |
| **-74 to -45** | **Furious Rival** | High plot risk. |
| **-100 to -75** | **Plotting Mutiny** | Peak mutiny risk. |

---

## Minion-to-Minion Relationships

Minions also calculate **Pair Opinion** (`-100` to `+100`) toward one another based on:
- Shared creature subtype (`+14`)
- Mutual permanent trait chemistry (`sameOpinion`, `likes`, `dislikes`)
- Accumulated breakroom drama (`pairMods`, clamped `-60` to `+60`), updated automatically at the end of turns when random pairs bond (`≥ +15`) or feud (`≤ -12`).

Friendships matter! If you bench a minion to the **Sideboard**, any active minion with **`≥ +15` Pair Opinion** toward them gets a **`-12` Opinion** memory (*"Benched my friend..."*) for 4 turns.

---

## Court Offices

You may appoint one active minion to each of three Court Offices (free action, 0 AP). Reassigning a role strips the previous holder and gives them **`-12` Opinion** for 4 turns.

| Court Office | Holder Opinion | Passive / Special Effect | Watch Out For |
| :--- | :---: | :--- | :--- |
| **Right-Hand Lieutenant** | **`+22`** | **`+2` Authority** every turn. | Every other active **Ambitious** minion gets **`-10` Opinion** (4t) out of jealousy! |
| **Court Jester** | **`+15`** *(or **`-24`**)* | **`-8` Stress** every turn. | Never give this to an *Arrogant*, *Stoic*, *Pious*, or *Ambitious* minion—they feel humiliated (`-24` Opinion). |
| **Designated Skullclamp Volunteer** | **`-32`** | Draws the short straw during *Skullclamp* / sacrifice Spell Events, sparing your favorite minions. | Almost guaranteed to push the holder into plotting territory unless managed or sideboarded. |

---

## Sideboarding (The Time-Out Barracks)

You can bench any minion to the **Sideboard** for free (0 AP):
- Immediately removes their Court Office and **cancels any active Plot they lead**.
- Excluded from average Opinion calculations, Spell Events, and end-of-turn drama.
- Any active friend (`≥ +15` Pair Opinion) loses **`-12` Opinion** (4t).
- Recalling a minion from the Sideboard gives them **`+12` Opinion** (4t) for welcoming them back.

---

## Rebel Plots

When a minion's Opinion drops to **`≤ -35`**, they become a plot threat:
- **Hatching**: At the end of each turn, if fewer than **2 plots** are active, a hostile minion (`≤ -35`) not already leading a plot has a **`65%` chance** to start one at **`30%` progress** (such as *"The 'Rule 0' Intervention"*, *"Plot to Tuck Commander to the Bottom of the Library"*, *"Petition to Swap Commanders"*, or *"Great Mana-Rock Strike"*).
- **Advancement**: Each turn, active plots advance by **`+28` to `+41` progress** (so a plot usually fires within 2–3 turns if ignored).
- **When a Plot Hits `100%`**:
  - **`-16` Authority**
  - **`+14` Stress**
  - Commander gains **Boardwipe Paranoid** (3 turns)

### Three Ways to Stop a Plot
1. **Out-Scheme the Leader**: Use **Gossip / Scheme** on the plot leader. On a roll of `≥ 5`, you immediately foil the plot, gain **`+8` Authority**, and earn **`+10` Opinion** (respect!) from the leader.
2. **Win Them Over**: Raise the leader's Opinion above **`-20`** before the end of turn (via *Banter*, *Bribe*, *Rally the 99*, or an Event choice)—the plot automatically collapses!
3. **Bench Them**: Send the plot leader to the **Sideboard** to cancel their plot immediately (mind their friends' Opinion).
