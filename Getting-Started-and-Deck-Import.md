# Getting Started & Deck Import

You can jump straight into one of four curated **Preset Decks** or upload/paste any custom Magic: The Gathering Commander decklist.

---

## Preset Decks

| Preset | Commander | Vibe |
| :--- | :--- | :--- |
| **Krenko's Goblin Workplace Violations** | *Krenko, Mob Boss* | Chaotic, reckless mono-red Goblin tribal with *Skullclamp*, *Goblin Bombardment*, and *Blasphemous Act*. |
| **Atraxa's Aggressive Counter Bureaucracy** | *Atraxa, Praetors' Voice* | Perfectionist four-color proliferate court featuring *Rhystic Study*, *Doubling Season*, *Cyclonic Rift*, and *Oko, Thief of Crowns*. |
| **Edgar Markov's Dysfunctional Dinner Party** | *Edgar Markov* | Dramatic, bloodthirsty Mardu Vampires with *Sanguine Bond*, *Exquisite Blood*, and *Sorin, Imperious Bloodlord*. |
| **Chatterfang's Woodland Uprising** | *Chatterfang, Squirrel General* | Swarm-bonded Golgari Squirrel/token mischief with *Parallel Lives*, *Scute Swarm*, and *Craterhoof Behemoth*. |

---

## Importing Your Own Decklist

Open the **Upload / Paste Deck** modal to bring in your own deck. Supported formats include:

- **Plain text exports** from Moxfield, Archidekt, MTGO, Arena, and EDHREC (with or without counts like `1` or `1x`, set codes like `(CMM) 123`, or section headers like `Commander:`, `Creatures:`, `Instants:`, `Lands:`).
- **CSV exports** (Archidekt, Moxfield, ManaBox) with columns such as `Name` / `Card Name`, `Type`, and `Section` / `Category` / `Board`.
- **File drag-and-drop**: `.txt`, `.dec`, `.dek`, `.csv`, `.cod`, `.mwdeck`.

### How Cards Are Parsed & Classified

1. **Commander Detection**:
   - Explicitly detected via `*CMDR*`, `*Commander*`, `[Commander]`, `Commander:` prefixes, or a `Commander` section header.
   - Otherwise inferred from Legendary Creature status—and you can always crown a different creature in the **Deck Review** step.
2. **Only Creatures Join the Court**:
   - Strictly **front-face Creature** cards (including Artifact Creatures and Enchantment Creatures) become Court minions.
   - All other non-basic cards (Instants, Sorceries, non-creature Artifacts, non-creature Enchantments, Planeswalkers, and Utility Lands) go into the **Spellbook (Event Pool)**.
   - **Unknown cards default safely to Spell Events**, never fake minions.
   - **Double-faced cards** (`Front // Back`) are evaluated by their front face.
3. **Skipped Cards**:
   - **Basic Lands** (*Plains*, *Island*, *Swamp*, *Mountain*, *Forest*, *Wastes*, and Snow-Covered basics) are automatically filtered out.
   - Cards under `Sideboard` or `Maybeboard` headers are skipped during main-deck import.
   - Duplicate entries are deduplicated (singleton Commander rules).

### Scryfall Enrichment & Offline Fallback

- With **Auto-enrich via Scryfall** enabled, the game batches your cards through `/api/cards/collection` (backed by a local SQLite cache) to fetch exact `type_line`, `mana_cost`, `color_identity`, printed `power`/`toughness`, `art_crop`, and full card scans.
- If offline or if a card isn't returned, the engine falls back to its built-in **~295-card Commander staple database** and strict whole-word keyword heuristics (checking non-creature spell/land/artifact/enchantment/planeswalker terms *before* creature types).

### Deck Review & Live Reclassification

Before starting your reign, the **Deck Review** screen lets you:
- Filter cards by **All**, **Court (Creatures Only)**, or **Event Spells**.
- Pick or change your **Commander**.
- Move any misclassified card between the Court and Spellbook.

Even after a campaign starts, you can open any minion's inspector modal and move a stray non-creature out of the Court into the **Spellbook**.

### Hover Previews & Card Art

Every card mention across the Chronicle, Spell Events, Roster, Minion Inspector, Spellbook, and Deck Review displays the **original Magic card image on hover**, with procedural color-identity SVG fallbacks whenever art is loading or offline.
