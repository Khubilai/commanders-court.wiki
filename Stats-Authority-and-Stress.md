# Stats, Authority & Stress

Every creature in Commander's Court runs on authentic Magic **Power & Toughness**, while the Commander additionally manages **Authority** and **Stress**.

---

## Power & Toughness (`PWR` / `TGH`)

Every Commander and minion has two core stats derived from their printed MTG values (via Scryfall or the built-in staple DB, with a deterministic creature-type fallback when unavailable):

- **Power (`PWR`)**: Combat clout, intimidation, and winning courtyard spars.
- **Toughness (`TGH`)**: Resilience, social composure during **Banter**, and intrigue rolls during **Gossip/Scheme**.

### How Effective P/T Is Calculated
Effective Power and Toughness are recalculated live:
1. Start from **Printed P/T** (variable `*` or `X` values default to `0`).
2. If a temporary trait applies a **Base Override** (such as **3/3 Elk** from *Oko, Thief of Crowns* / *Beast Within*), base P/T is replaced by that override (`3/3`).
3. Add all stat modifiers from **Permanent Traits** and **Temporary Traits**.
4. Clamp each final stat to a minimum of **`0`**.

### Where P/T Matters Mechanically
- **Banter**: Uses `Commander TGH` in the roll.
- **Gossip / Scheme**: Uses `Commander TGH` in the roll (including for foiling active plots!).
- **Spar**: Compares `Commander PWR` vs. `Minion TGH` and total `PWR + TGH` between Commander and minion.
- **Bribe**: Commanders with `PWR + TGH ≥ 8` automatically qualify for the big-bribe tier.
- **Rally the 99**: Commanders with `PWR + TGH ≥ 8` grant `+10` Opinion instead of `+6`.
- **Event Checks & Bonus Choices**:
  - Instant Spell Events roll `max(PWR, TGH) + random(0..4)` against `6`.
  - Commanders with `PWR ≥ 5` unlock a bonus **"Flex your P/T frame"** choice on procedural events (`+9` Authority, cheers Bloodthirsty/Reckless minions).
  - Commanders with `PWR ≤ 2` unlock sneaky options on certain signature events (like swapping *Sol Ring* with a painted curtain ring).

---

## Authority (`0–100`)

Authority measures your political grip on the Command Zone. Campaigns begin at **`72` Authority**.

### Direct Effects of Authority

| Threshold | Effect |
| :--- | :--- |
| **≥ 85 Authority** | **+8 Opinion** with all minions (*"Commands awe in the Command Zone"*). |
| **≥ 75 Authority** | Meets the Authority requirement for Victory (**Beloved Legend of the Table!** — also requires Turn ≥ 6 and Avg Opinion ≥ +45). |
| **26 – 84 Authority** | Neutral — no passive opinion modifier. |
| **≤ 25 Authority** | **-14 Opinion** with all minions (*"Weak grip on the Command Zone"*), making rebel plots much more likely. |
| **≤ 0 Authority** | Triggers Defeat (**Mutiny in the 99!**). If you keep playing in exile, Authority resets to `20`. |

### Sources of Authority Change

- **Gains**:
  - Spell Event choices (`+2` to `+10`)
  - **Foiling a Plot** via Gossip/Scheme (`+8`)
  - **Rally the 99** (`+5`)
  - **Sparring** (`+5` with Bloodthirsty/Reckless/Feral minions; `+4` when overpowering other minions)
  - **Adoring Minion Gift** (`+4` randomly at end of turn if someone has `≥ +60` Opinion)
  - **Gossip / Scheme** success (`+3`)
  - **Right-Hand Lieutenant** passive (`+2` every turn)
- **Losses**:
  - **Triggered Rebel Plot** (`-16`)
  - **Stress Break** (`-8`)
  - **Ignoring an unresolved Spell Event** at end of turn (`-3`)
  - Certain conciliatory or chaotic Spell Event choices (`-2` to `-10`)

---

## Stress (`0–100`)

Stress is a *Crusader Kings*-style personality tension gauge. Campaigns begin at **`10` Stress**.

### How Event Choices Affect Stress
Most Spell Event choices carry personality tags (e.g., `bold`, `cautious`, `greedy`, `generous`, `ambitious`, `humble`, `loyal`, `scheming`, `honest`, `chaotic`, `lawful`, `cruel`).
- For **each permanent trait** on your Commander:
  - If the choice matches any tag in `stressFit` → **`-12` Stress**.
  - If the choice matches any tag in `stressClash` → **`+16` Stress**.
- Some choices also apply a flat Stress modifier on top of the trait calculation. The resulting Stress delta is previewed as a badge right on each choice button.

### Stress Breaks (`≥ 85` Stress)
Below `85`, Stress has **no direct mechanical penalty** (the Stress bar changes color to warning at `40` and danger red at `70`).

If you **end your turn at `≥ 85` Stress**, a **Stress Break** immediately triggers:
1. Stress resets to **`45`**.
2. You lose **`-8` Authority**.
3. Your Commander gains one random **4-turn coping trait**:

| Coping Trait | Duration | Stat Mod | General Opinion | Extra Note |
| :--- | :---: | :---: | :---: | :--- |
| **Asking "Pay the 1?"** | 4 turns | — | **-18** | Also gives `-2` to Banter rolls. |
| **Combo Monologuing** | 4 turns | `0 / -1` | **-14** | Everyone desperately pretends to be tapped. |
| **Boardwipe Paranoid** | 4 turns | `-1 / +2` | **-10** | Built a bunker under the Command Zone. |
| **Drunk on Treasure** | 4 turns | `+1 / 0` | **+10** | Surprisingly popular! Also boosts Bribe tier. |

### Other Ways Stress Changes
- **Gains**: Triggered rebel plots (`+14`), trying to Bribe an *Honest* or *Pious* minion (`+8`).
- **Relief**: **De-Stress** action (`-22` + *Unbothered & Vibing* for 2t), **Court Jester** passive (`-8`/turn), successful **Banter** (`-6`), **Adoring Minion Gift** (`-6`), and relaxing Spell Event choices.
