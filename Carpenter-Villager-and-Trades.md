# Carpenter Villager & Trade Table

## Getting a Carpenter Villager

Place **any of the 13 Sawmill variants** near an unemployed villager. All 13 Sawmills are registered in the `minecraft:acquirable_job_site` POI tag, so an unemployed villager will automatically claim it and become a **Carpenter**.

The Carpenter wears a custom pixel-art outfit featuring:
- A weathered leather apron speckled with wood sawdust and crossed leather back straps
- A leather work cap with a yellow carpenter's pencil tucked on the side
- A tool belt carrying a measuring tape, metal square, hammer, and hand-saw

---

## How Trade Randomization Works

Just like Minecraft's **Shepherd** (wool colors) and **Mason** (stone variants), the Carpenter does **not** lock specific wood species to specific tiers. Whenever a Carpenter rolls a wood buy or sell trade, the Overworld wood type is picked **randomly** from all 10 Overworld wood species:

> `Oak` · `Spruce` · `Birch` · `Jungle` · `Acacia` · `Dark Oak` · `Mangrove` · `Cherry` · `Pale Oak` · `Poplar`

All trades are **100% data-driven** (via `data/sawmill-carpenter/villager_trade/` and `trade_set/`), meaning server admins and modpack authors can customize or override them with standard datapacks.

---

## Complete Trade Table (All 5 Levels)

### Level 1 — Novice
| Trade Type | Wants (Player Gives) | Gives (Player Receives) | Max Uses | Villager XP |
| :--- | :--- | :--- | :---: | :---: |
| **Buy (Random Overworld Log)** | `16x <Random Overworld Log>` | `1x Emerald` | `16` | `2` |
| **Buy (Sticks)** | `32x Stick` | `1x Emerald` | `16` | `2` |
| **Sell (Random Overworld Planks)** | `1x Emerald` | `16x <Random Overworld Planks>` | `16` | `1` |
| **Sell (Ladders)** | `1x Emerald` | `4x Ladder` | `16` | `1` |

### Level 2 — Apprentice
| Trade Type | Wants (Player Gives) | Gives (Player Receives) | Max Uses | Villager XP |
| :--- | :--- | :--- | :---: | :---: |
| **Buy (Random Overworld Log)** | `16x <Random Overworld Log>` | `1x Emerald` | `16` | `10` |
| **Buy (Charcoal)** | `12x Charcoal` | `1x Emerald` | `16` | `10` |
| **Sell (Random Sapling / Propagule)** | `2x Emerald` | `1x <Random Overworld Sapling>` | `12` | `5` |
| **Sell (Barrels)** | `1x Emerald` | `4x Barrel` | `12` | `5` |
| **Sell (Composters)** | `1x Emerald` | `4x Composter` | `12` | `5` |

### Level 3 — Journeyman
| Trade Type | Wants (Player Gives) | Gives (Player Receives) | Max Uses | Villager XP |
| :--- | :--- | :--- | :---: | :---: |
| **Buy (Random Stripped Log)** | `16x <Random Stripped Overworld Log>` | `1x Emerald` | `16` | `20` |
| **Sell (Random Sapling / Propagule)** | `2x Emerald` | `1x <Random Overworld Sapling>` | `12` | `10` |
| **Sell (Random Trapdoors)** | `1x Emerald` | `4x <Random Overworld Trapdoor>` | `12` | `10` |
| **Sell (Random Hanging Signs)** | `1x Emerald` | `4x <Random Overworld Hanging Sign>` | `12` | `10` |

### Level 4 — Expert
| Trade Type | Wants (Player Gives) | Gives (Player Receives) | Max Uses | Villager XP |
| :--- | :--- | :--- | :---: | :---: |
| **Buy (Bamboo Blocks)** | `16x Bamboo Block` | `1x Emerald` | `16` | `30` |
| **Buy (Crimson Stems)** | `12x Crimson Stem` | `1x Emerald` | `16` | `30` |
| **Buy (Warped Stems)** | `12x Warped Stem` | `1x Emerald` | `16` | `30` |
| **Sell (Random Stripped Logs)** | `2x Emerald` | `8x <Random Stripped Overworld Log>` | `12` | `15` |
| **Sell (Chiseled Bookshelf)** | `3x Emerald` | `1x Chiseled Bookshelf` | `12` | `15` |
| **Sell (Note Blocks)** | `3x Emerald` | `2x Note Block` | `12` | `15` |

### Level 5 — Master
| Trade Type | Wants (Player Gives) | Gives (Player Receives) | Max Uses | Villager XP |
| :--- | :--- | :--- | :---: | :---: |
| **Sell (Jukebox)** | `12x Emerald` | `1x Jukebox` | `6` | `30` |
| **Sell (Bamboo Mosaic)** | `4x Emerald` | `8x Bamboo Mosaic` | `12` | `30` |
| **Sell (Crimson Planks)** | `4x Emerald` | `8x Crimson Planks` | `12` | `30` |
| **Sell (Warped Planks)** | `4x Emerald` | `8x Warped Planks` | `12` | `30` |
