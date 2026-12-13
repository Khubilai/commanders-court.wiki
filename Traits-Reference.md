# Traits Reference

Traits drive everything in Commander's Court: P/T stats, minion opinion chemistry, Stress reactions, and special unlocked event choices.

---

## Permanent Traits (24)

Every Commander and minion receives permanent traits based on the built-in staple DB, creature subtype keywords, oracle text cues (e.g., *Treasure* → Greedy, *sacrifice* → Sadistic, `PWR ≥ 6` → Colossal, *graveyard* → Undying, *token* → Swarm-Bonded), and deterministic fallback picks that avoid opposite-trait pairs (*Reckless/Cautious*, *Greedy/Generous*, *Honest/Scheming*, *Bloodthirsty/Pacifist*, *Stoic/Dramatic*, *Humble/Arrogant*, *Colossal/Tiny*, *Chaotic/Perfectionist*).

| Trait | P/T Mod | General Opinion | Same-Trait Opinion | Likes | Dislikes | Stress Fit (`-12`) | Stress Clash (`+16`) |
| :--- | :---: | :---: | :---: | :--- | :--- | :--- | :--- |
| 🔥 **Reckless** | `+1/-1` | `0` | `+16` | Chaotic (+15), Bloodthirsty (+12), Feral (+10) | Cautious (-22), Perfectionist (-15) | `bold`, `chaotic` | `cautious` |
| 🛡 **Cautious** | `-1/+2` | `0` | `+14` | Stoic (+14), Perfectionist (+12) | Reckless (-22), Chaotic (-18) | `cautious` | `bold`, `chaotic` |
| 🪙 **Greedy** | — | `-4` | `-10` | Scheming (+12), Ambitious (+8) | Generous (-18), Pious (-12) | `greedy` | `generous` |
| 🎁 **Generous** | — | `+10` | `+18` | Loyal (+16), Humble (+14), Pacifist (+14) | Greedy (-22), Sadistic (-25) | `generous` | `greedy`, `cruel` |
| ♛ **Ambitious** | `+1/0` | `-5` | `-24` | Scheming (+10) | Humble (-12), Feeble (-10) | `ambitious`, `bold` | `humble` |
| 🤝 **Loyal** | `0/+1` | `+10` | `+18` | Honest (+16), Generous (+16), Pious (+10) | Scheming (-25), Sadistic (-18) | `loyal`, `honest` | `scheming`, `cruel` |
| 🗝 **Scheming** | — | `-6` | `+8` | Ambitious (+12), Greedy (+10) | Honest (-26), Loyal (-14) | `scheming` | `honest` |
| ⚖ **Honest** | — | `+8` | `+18` | Loyal (+18), Pious (+14), Humble (+12) | Scheming (-28), Greedy (-12) | `honest`, `loyal` | `scheming` |
| 🎲 **Chaotic** | `+1/0` | `0` | `+22` | Reckless (+16), Dramatic (+14), Feral (+12) | Perfectionist (-25), Stoic (-20), Cautious (-16) | `chaotic`, `bold` | `cautious`, `lawful` |
| ✦ **Perfectionist** | `+1/+1` | `-3` | `+14` | Cautious (+12), Stoic (+12), Pious (+10) | Chaotic (-25), Feral (-20), Reckless (-16) | `lawful`, `cautious` | `chaotic` |
| ⚔ **Bloodthirsty** | `+2/-1` | `-8` | `+15` | Sadistic (+16), Reckless (+14), Feral (+12) | Pacifist (-30), Humble (-10) | `bold`, `cruel` | `generous`, `cautious` |
| 🕊 **Pacifist** | `-2/+2` | `+8` | `+20` | Generous (+18), Humble (+14), Pious (+12) | Bloodthirsty (-30), Sadistic (-30), Reckless (-14) | `generous`, `cautious` | `bold`, `cruel` |
| 🩸 **Sadistic** | `+1/0` | `-12` | `+10` | Bloodthirsty (+16), Scheming (+10) | Generous (-26), Pious (-26), Pacifist (-28) | `cruel` | `generous` |
| ☀ **Pious** | `0/+1` | `+4` | `+18` | Honest (+14), Loyal (+12), Perfectionist (+10) | Sadistic (-28), Greedy (-16), Feral (-14) | `lawful`, `honest` | `cruel`, `greedy` |
| 🗿 **Stoic** | `0/+2` | `0` | `+16` | Cautious (+14), Perfectionist (+12) | Dramatic (-24), Chaotic (-20) | `cautious` | `chaotic` |
| 🎭 **Dramatic** | — | `+3` | `+14` | Chaotic (+14), Arrogant (+8) | Stoic (-24), Cautious (-12) | `bold`, `chaotic` | `cautious` |
| 🌱 **Humble** | — | `+10` | `+16` | Generous (+15), Honest (+14), Loyal (+12) | Arrogant (-26), Ambitious (-12) | `humble`, `generous` | `ambitious` |
| 👁 **Arrogant** | `+1/-1` | `-10` | `-22` | Dramatic (+10), Perfectionist (+10) | Humble (-12), Feeble (-12) | `ambitious` | `humble` |
| 🥀 **Feeble** | `-1/-1` | `0` | `+14` | Pacifist (+14), Generous (+12) | Bloodthirsty (-16) | `cautious` | `bold` |
| ⛰ **Colossal** | `+2/+2` | `+2` | `+12` | Bloodthirsty (+10), Stoic (+10) | Tiny (-8) | `bold` | `scheming` |
| 🐁 **Tiny** | `-1/-1` | `+4` | `+18` | Swarm-Bonded (+14), Chaotic (+10) | Colossal (-10) | `scheming`, `cautious` | — |
| 🐾 **Feral** | `+2/-1` | `-6` | `+18` | Chaotic (+14), Bloodthirsty (+12), Reckless (+10) | Perfectionist (-20), Pious (-14) | `chaotic`, `bold` | `lawful` |
| 💀 **Undying** | `0/+1` | `-4` | `+16` | Sadistic (+10), Stoic (+10) | Pious (-14) | — | — |
| 🐝 **Swarm-Bonded** | `+1/+1` | `+4` | `+26` | Loyal (+14), Tiny (+12) | Arrogant (-18) | `loyal` | `ambitious` |

---

## Temporary Traits (18)

Temporary traits are gained from Spell Events, direct actions, autonomous breakroom moments, and Stress Breaks. They tick down by 1 turn at the start of each new turn and expire automatically.

| Trait | Default Duration | P/T Effect | Commander General Opinion | Minion Mood Modifier | Flavor |
| :--- | :---: | :---: | :---: | :---: | :--- |
| 🤢 **Summoning Sick** | 2t | `-1/0` | `0` | — | Still dizzy from entering the battlefield. |
| 💤 **Tapped Out** | 2t | `-2/-1` | `-4` | — | Lying sideways on the carpet, refusing to participate. |
| 🏜 **Mana-Screwed** | 3t | `-1/-1` | `-6` | — | Staring bitterly at two lands and a dream. |
| 🌊 **Mana-Flooded** | 3t | `0/+1` | `0` | — | Drowning in mana with literally nothing to cast. |
| 📢 **Asking "Pay the 1?"** | 4t | — | `-18` | — | Follows everyone into the kitchen asking if they pay 1 mana. *(Also `-2` Banter roll on Commander.)* |
| ⚡ **Greaves Zoomies** | 4t | `+2/0` | `-4` | — | Sprinting through the halls at 3 AM in loud metal boots. |
| 🪖 **Skullclamped** | 3t | `+1/-1` | `-5` | `-22` | Wearing a suspiciously tight helmet (+1/-1) for "card advantage." |
| ✨ **Main Character Aura** | 4t | `+1/+1` | `+16` | — | Radiating inexplicable foil-card +1/+1 anthem charisma. *(Also `+2` Banter roll on Commander.)* |
| 🦌 **3/3 Elk** | 3t | **Base `3/3`** | `-10` | `-16` | Lost all abilities, became a base 3/3 Elk, and is currently chewing on a tapestry. |
| 🔥 **Mildly On Fire** | 2t | `+2/-1` | `-8` | — | Running in circles; surprisingly intimidating. |
| 🥂 **Drunk on Treasure** | 3t | `+1/0` | `+10` | `+14` | Tipping the castle staff in shiny gold tokens. *(Boosts Bribe tier on Commander.)* |
| 👀 **Boardwipe Paranoid** | 4t | `-1/+2` | `-10` | — | Built a bunker beneath the Command Zone just in case. |
| 🗣 **Combo Monologuing** | 3t | `0/-1` | `-14` | — | Explaining a 6-card infinite loop nobody asked about. |
| 😤 **Goaded** | 2t | `+2/-1` | `-6` | `-10` | Furious and legally obligated to swing at somebody. |
| 🌿 **Unbothered & Vibing** | 3t | `0/+1` | `+12` | `+12` | Moisturized. Untapped. In their lane. |
| 🪦 **Graveyard Mulch** | 3t | `+1/-1` | `-10` | — | Freshly reanimated and trailing suspicious moss everywhere. |
| 🛡 **Hexproof Ego** | 4t | `0/+2` | `+6` | — | Literally cannot be targeted by constructive criticism. |
| 💦 **Carrying the Mana Base** | 3t | `-1/-1` | `-6` | `-14` | Tapped every single turn since Turn 1 and wants overtime pay. |
