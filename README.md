# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798835622). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 114 Horde | - (100%) | 2g 28s (21s 6c, +987%) | 247 | List now |
| Enchanted Lute | 119 Alliance | - (56%) | 15s 83c (2s 22c, +613%) | 228 | List now |
| Dreamweave Gloves | 114 Horde | - (98%) | 42g 56s (6g 37s, +568%) | 52 | List now |
| Draught of Dream Vision | 111 Alliance | - (34%) | 49s 0c (7s 73c, +534%) | 62 | List now |
| Thick Armor Kit | 116 Neutral | - (61%) | 2g 39s (38s 27c, +527%) | 36 | List now |
| Rough Sharpening Stone | 113 Horde | 43% (42%) | 25c (4c, +525%) | 805 | List now |
| Silver Skeleton Key | 110 Alliance | 31% (31%) | 7s 46c (1s 21c, +517%) | 371 | List now |
| Hillman's Shoulders | 113 Horde | - (100%) | 3g 38s (59s 5c, +474%) | 365 | List now |
| Minor Arcane Elixir | 119 Alliance | 27% (26%) | 2s 84c (55c, +416%) | 314 | List now |
| Coarse Blasting Powder | 119 Alliance | - (28%) | 4s 92c (1s 1c, +387%) | 467 | List now |
| Gold Bar | 121 Neutral | - (61%) | 1g 50s (32s 65c, +359%) | 45 | List now |
| Molten Foundry | 110 Alliance | 32% (31%) | 9g 99s (2g 18s, +358%) | 100 | List now |
| Silver Bar | 116 Neutral | - (46%) | 99s 19c (22s 12c, +348%) | 83 | List now |
| Elixir of Minor Fortitude | 120 Horde | - (34%) | 1s 38c (34c, +306%) | 218 | List now |
| Goldthorn Tea | 110 Alliance | - (19%) | 8s 46c (2s 11c, +301%) | 719 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 124 Horde | - (100%) | 2s 2c (14g 10s, -100%) | 68 | Hold; buy to craft |
| Golden Scale Bracers | 111 Alliance | - (100%) | 16s 83c (6g 86s, -98%) | 229 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | - (46%) | 6c (1s 98c, -97%) | 3129 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 44c (60s 81c, -96%) | 46 | Hold; buy to craft |
| Linen Reagent Bag | 110 Alliance | - (100%) | 6s 20c (1g 6s, -94%) | 62 | Hold; buy to craft |
| Woolen Bag | 110 Alliance | - (64%) | 3s 97c (62s 48c, -94%) | 107 | Hold; buy to craft |
| Brown Linen Robe | 114 Horde | - (96%) | 2s 26c (31s 43c, -93%) | 94 | Hold; buy to craft |
| Dark Leather Cloak | 110 Alliance | - (100%) | 6s 42c (68s 14c, -91%) | 102 | Hold; buy to craft |
| Embossed Leather Gloves | 113 Horde | - (100%) | 1s 64c (14s 64c, -89%) | 396 | Hold; buy to craft |
| Red Linen Bag | 110 Alliance | - (100%) | 3s 22c (27s 98c, -88%) | 253 | Hold; buy to craft |
| Greater Mana Potion | 121 Neutral | - (46%) | 2s 0c (16s 48c, -88%) | 40 | Hold; buy to craft |
| Fine Leather Pants | 110 Alliance | - (100%) | 35s 40c (2g 60s, -86%) | 28 | Hold; buy to craft |
| Crimson Silk Pantaloons | 113 Horde | - (100%) | 24s 85c (1g 45s, -83%) | 79 | Hold; buy to craft |
| Boiled Clams | 116 Neutral | - (30%) | 1s 0c (5s 59c, -82%) | 282 | Hold; buy to craft |
| Baked Salmon | 117 Neutral | - (100%) | 11s 54c (58s 81c, -80%) | 595 | Hold; buy to craft |

<!-- /markets -->

## The app

Download the companion from the [latest release](https://github.com/jshcrowthe/ArbiterMate-public/releases/latest): `ArbiterMate-macos` for a Mac, `ArbiterMate.exe` for Windows. It installs the addon, keeps it current, and updates itself from these releases.

## The sales feed

Every hour, the `Poll` workflow reads each WoW Forever auction house from Blizzard's API, works out what sold from how listings change between snapshots, and publishes the result:

- [`feed.json`](https://github.com/jshcrowthe/ArbiterMate-public/releases/download/feed/feed.json): per auction house and item, units sold a day, average sale price, cheapest listing, units listed, price swing, and how much is bought to resell. Companions download this.
- **Markets now**, above: what is heating up and where prices moved, rewritten by each poll.
- `state.tar.gz` (same release): the poller's state, four weeks of sales per house (the last week by the hour, older weeks by the day), carried from run to run.

Blizzard's API names no sellers or buyers, so neither does this feed.

The poller and this workflow are built and deployed from ArbiterMate's `server/` folder; edit them there.
