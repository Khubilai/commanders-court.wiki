# Turn Loop & Actions

Each turn represents one dramatic chapter in your Castle. You start with **2 Action Points (AP)** (`maxAp: 2`) and **1 active Spell Event**.

At the start of a new campaign (Turn 1), the engine seeds a bit of life into the Court right away:
- Your first minion starts with **Summoning Sick** (2 turns).
- Your second minion starts with **Unbothered & Vibing** (3 turns).
- Starting **Authority** is `72`; starting **Stress** is `10`.

---

## During Your Turn

### 1. Resolve the Active Spell Event *(0 AP)*
Every turn draws a Spell Event from your deck's Spellbook (preferring spells that have been cast the fewest times so your whole deck gets screentime).
- Picking a choice resolves the event immediately, updates **Stress**, **Authority**, **Memories**, and **Temporary Traits**, and checks win/loss milestones.
- **Warning:** If you click **Next Turn** without resolving the active event, you ignore it on the stack and lose **`-3` Authority**.

### 2. Direct Minion Actions *(1 AP each)*
Open any active (non-sideboarded) minion to interact with them. Each minion can be interacted with **once per turn** (unless noted otherwise) and costs **1 AP**:

| Action | Mechanics & Check | Outcomes |
| :--- | :--- | :--- |
| **Banter** *(Social)* | Rolls `Commander TGH + socialBonus + random(0..4)`.<br>`socialBonus`: `+2` if Commander is *Dramatic*, *Generous*, *Honest*, or has *Main Character Aura*; `-2` if *Arrogant* or *Asking "Pay the 1?"*. | - **Stoic minion & roll < 7**: `-10` Opinion (4t).<br>- **Success (`roll ≥ 5` or minion is *Dramatic* / *Generous* / *Humble*)**: `+20` Opinion (if *Dramatic*/*Humble*) or `+15` Opinion (5t), and **`-6` Stress**.<br>- **Fail**: `-8` Opinion (3t). |
| **Bribe** *(Treasure)* | Checked against minion & Commander traits and total P/T. | - **Minion is *Honest* or *Pious***: Backfires! `-20` Opinion (5t) and **`+8` Stress**.<br>- **Big Bribe** (minion is *Greedy*/*Scheming*, Commander is *Greedy*/*Drunk on Treasure*, or Commander `PWR + TGH ≥ 8`): `+26` Opinion (if *Greedy*) or `+18` Opinion (5t), plus gives minion *Drunk on Treasure* (3t).<br>- **Standard Gift**: `+10` Opinion (4t). |
| **Spar** *(P/T Brawl)* | Compares Commander and minion effective **Power & Toughness**. | - **Minion is *Pacifist* or *Feeble***: `-18` Opinion (5t) and gives minion *Tapped Out* (2t).<br>- **Minion is *Bloodthirsty*, *Reckless*, or *Feral***: Loves it! `+24` Opinion (5t) and **`+5` Authority**.<br>- **Commander wins** (`Cmdr PWR ≥ Minion TGH` OR `Cmdr PWR+TGH ≥ Minion PWR+TGH`): `+12` Opinion (4t) and **`+4` Authority**.<br>- **Minion wins**: `-6` Opinion (3t) and Commander becomes *Summoning Sick* (2t). |
| **Gossip / Scheme** *(Intrigue)* | Rolls `Commander TGH + intrigueBonus + random(0..4)`.<br>`intrigueBonus`: `+3` if Commander is *Scheming*, *Cautious*, or *Ambitious*. | - **Minion leads an active Plot & `roll ≥ 5`**: **Foils the plot!** `+10` Opinion (4t) and **`+8` Authority**.<br>- **Minion is *Honest* or *Loyal***: `-16` Opinion (4t).<br>- **Success (`roll ≥ 5` or minion is *Scheming*)**: `+18` Opinion (5t) and **`+3` Authority**.<br>- **Fail**: `-14` Opinion (4t). |

### 3. Commander Self-Actions *(1 AP each)*

| Action | Cost | Effect |
| :--- | :--- | :--- |
| **Rally the 99** | 1 AP | All active minions gain a 3-turn Opinion memory (**`+10`** if Commander has `PWR + TGH ≥ 8` or is *Generous*, *Loyal*, or *Dramatic*; otherwise **`+6`**), and you gain **`+5` Authority**. |
| **De-Stress** | 1 AP | Reduces Stress by **`-22`** and grants Commander **Unbothered & Vibing** for 2 turns (`+0/+1` TGH, `+12` general Opinion). |

### 4. Free Court Management *(0 AP)*
- **Assign / Revoke Court Offices** (*Right-Hand Lieutenant*, *Court Jester*, *Designated Skullclamp Volunteer*).
- **Sideboard (Bench) / Recall** any minion.

---

## End-of-Turn Resolution Order

When you advance to the next turn, the simulation runs these steps in exact order:

1. **Unresolved Event Check**: If you skipped the active Spell Event, lose **`-3` Authority**.
2. **Reset Turn Counters**: Turn increments, AP refills to `2`, and per-minion interaction flags reset.
3. **Decay Temporary Traits & Memories**: All temporary traits (Commander + minions) and minion memories lose 1 turn of duration and expire at `0`.
4. **Court Office Passives**:
   - Active **Court Jester**: **`-8` Stress**.
   - Active **Right-Hand Lieutenant**: **`+2` Authority**.
5. **Autonomous Minion-to-Minion Drama** *(if ≥ 2 active minions)*:
   - Two random active minions interact based on their pair opinion:
     - **Pair Opinion ≥ +15**: Friendship deepens (`+8` pair modifier, clamped `-60` to `+60`).
     - **Pair Opinion ≤ -12**: Petty feud escalates (`-10` pair modifier).
     - **Neutral (`-11` to `+14`)**: `45%` chance one minion spontaneously gains a 3-turn temporary trait (*Unbothered & Vibing*, *Carrying the Mana Base*, *Combo Monologuing*, or *Drunk on Treasure*).
6. **Adoring Minion Gift**:
   - If any active minion has **`≥ +60` Opinion**, there is a `45%` chance one brings you artisanal mana-espresso (**`+4` Authority**, **`-6` Stress**).
7. **Rebel Plots**:
   - Existing plots **collapse** if their leader is sideboarded or rises above **`-20` Opinion**.
   - Remaining plots gain **`+28` to `+41` progress**. At **`≥ 100`**, the plot triggers: **`-16` Authority**, **`+14` Stress**, and Commander becomes **Boardwipe Paranoid** (3t).
   - If any active minion has **`≤ -35` Opinion** and fewer than 2 plots are active, there is a `65%` chance a hostile minion starts a new plot at `30%` progress.
8. **Stress Break Check**:
   - If **Stress ≥ 85**, a **Stress Break** fires (Stress resets to `45`, **`-8` Authority**, and Commander gets a 4-turn coping trait).
9. **Milestones & Next Event**:
   - Checks for *Mutiny in the 99!* or *Beloved Legend of the Table!*, then draws the next Spell Event.
