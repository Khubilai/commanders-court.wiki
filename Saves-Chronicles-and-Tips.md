# Saves, Chronicles & Strategy Tips

## Campaign Saves & Shareable Chronicles

Commander's Court runs instantaneously in your browser while backed by a lightweight Hono + SQLite server (`apps/api`):

- **Save & Load Campaigns**: Persist your full court state—including turn count, Authority, Stress, minions, traits, memories, active plots, and Chronicle history—to SQLite via `/api/campaigns` so you can resume your reign later.
- **Shareable Chronicles**: Snapshot your deck's funniest moments and Court drama into a shareable Chronicle link via `/api/chronicles`.
- **Dark & Light Themes**: Toggle cleanly between dark and light themes at any time.

---

## Practical Strategy Tips

1. **Appoint a Court Jester and Lieutenant on Turn 1**:
   - Both roles cost **0 AP** and pay dividends every single turn: **`+2` Authority/turn** from your *Right-Hand Lieutenant* and **`-8` Stress/turn** from your *Court Jester*.
   - **Check traits before naming a Jester!** Avoid *Arrogant*, *Stoic*, *Pious*, or *Ambitious* minions (they get `-24` Opinion instead of `+15`).
   - If you have multiple *Ambitious* minions, know that naming a Lieutenant makes the other *Ambitious* ones jealous (`-10` Opinion for 4 turns).

2. **Watch the `85` Authority & `85` Stress Thresholds**:
   - Keeping **Authority ≥ 85** gives a free **`+8` Opinion** boost to your entire deck.
   - Never let **Authority drop to ≤ 25** if you can help it—the **`-14` Opinion** penalty hits everyone at once and can trigger a wave of rebel plots.
   - If **Stress climbs near 85**, either pick a trait-aligned event choice (`-12` Stress per matching trait) or spend 1 AP on **De-Stress** (`-22` Stress + *Unbothered & Vibing* for `+12` general Opinion!).

3. **Read Your Minions' Traits Before Spending AP**:
   - **Banter** shines with *Dramatic*, *Generous*, and *Humble* minions (and relieves `-6` Stress!). Skip it on *Stoic* minions unless your Toughness is high.
   - **Bribe** is huge on *Greedy* (`+26`) and *Scheming* (`+18`) minions—but **never** bribe an *Honest* or *Pious* minion (`-20` Opinion and `+8` Stress).
   - **Spar** is an easy `+24` Opinion and `+5` Authority on *Bloodthirsty*, *Reckless*, or *Feral* minions, even if they're bigger than you! Never spar *Pacifist* or *Feeble* minions.
   - **Gossip / Scheme** is your primary anti-plot weapon: foiling a plot gives **`+8` Authority** and actually earns `+10` Opinion from the schemer!

4. **Don't Let Rebel Plots Reach `100%`**:
   - A triggered plot costs **`-16` Authority**, **`+14` Stress**, and gives you *Boardwipe Paranoid* (`-10` Opinion across the whole court).
   - If a minion drops to `≤ -35` Opinion and starts a plot, you have 2–3 turns to **Gossip/Scheme** them, boost them above **`-20` Opinion**, or **Sideboard** them before disaster strikes.

5. **Snowball Adoring Minions (`≥ +60` Opinion)**:
   - Once at least one active minion hits **`+60` Opinion**, you gain a `45%` chance every turn to receive artisanal mana-espresso (**`+4` Authority** and **`-6` Stress** for free).
