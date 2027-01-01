# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798846423). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| First Aid Kit | 117 Neutral | - (50%) | 95s 0c (8s 23c, +1054%) | 146 | List now |
| Rough Sharpening Stone | 113 Horde | 47% (42%) | 69c (7c, +886%) | 753 | List now |
| Gyrochronatom | 116 Neutral | - (23%) | 80s 0c (11s 41c, +601%) | 81 | List now |
| Draught of Dream Vision | 111 Alliance | - (34%) | 49s 0c (7s 73c, +534%) | 56 | List now |
| Enchanted Lute | 119 Alliance | - (53%) | 13s 92c (2s 42c, +475%) | 208 | List now |
| Mystery Stew | 110 Alliance | - (23%) | 30s 0c (5s 22c, +475%) | 74 | List now |
| Rockscale Cod | 110 Alliance | 46% (42%) | 45c (8c, +462%) | 2051 | List now |
| Light Armor Kit | 123 Alliance | - (34%) | 1s 13c (21c, +438%) | 112 | List now |
| Clever Poultice | 110 Alliance | - (23%) | 4s 50c (87c, +417%) | 424 | List now |
| Minor Arcane Elixir | 119 Alliance | 26% (25%) | 2s 93c (59c, +397%) | 287 | List now |
| Fire Protection Potion | 120 Horde | 71% (66%) | 73s 26c (14s 77c, +396%) | 67 | List now |
| Heavy Armor Kit | 113 Horde | 17% (16%) | 37s 64c (7s 86c, +379%) | 295 | List now |
| Silver Skeleton Key | 110 Alliance | 34% (31%) | 5s 85c (1s 25c, +368%) | 340 | List now |
| Rough Grinding Stone | 123 Alliance | - (23%) | 29c (7c, +314%) | 270 | List now |
| Longjaw Mud Snapper | 120 Horde | 45% (40%) | 61c (15c, +307%) | 930 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 124 Horde | - (100%) | 2s 9c (12g 21s, -100%) | 70 | Hold; buy to craft |
| Arclight Spanner | 110 Alliance | - (100%) | 4s 17c (2g 7s, -98%) | 27 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | 18% (41%) | 4c (1s 54c, -97%) | 3613 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 44c (58s 48c, -96%) | 43 | Hold; buy to craft |
| Linen Reagent Bag | 110 Alliance | - (100%) | 6s 22c (1g 3s, -94%) | 57 | Hold; buy to craft |
| Brown Linen Robe | 114 Horde | - (96%) | 2s 0c (31s 43c, -94%) | 84 | Hold; buy to craft |
| Woolen Bag | 110 Alliance | - (60%) | 4s 52c (52s 94c, -91%) | 114 | Hold; buy to craft |
| Strong Anti-Venom | 113 Horde | - (44%) | 2s 0c (18s 64c, -89%) | 29 | Hold; buy to craft |
| Dark Leather Cloak | 110 Alliance | - (100%) | 6s 82c (56s 85c, -88%) | 111 | Hold; buy to craft |
| Fine Leather Pants | 110 Alliance | - (100%) | 35s 40c (2g 60s, -86%) | 25 | Hold; buy to craft |
| Embossed Leather Gloves | 113 Horde | - (100%) | 1s 74c (11s 63c, -85%) | 462 | Hold; buy to craft |
| Red Linen Bag | 110 Alliance | 10% (100%) | 4s 6c (24s 11c, -83%) | 271 | Hold; buy to craft |
| Crimson Silk Pantaloons | 113 Horde | - (100%) | 24s 85c (1g 45s, -83%) | 70 | Hold; buy to craft |
| Big Bronze Bomb | 119 Alliance | - (76%) | 32s 50c (1g 88s, -83%) | 43 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (77%) | 5s 89c (31s 94c, -82%) | 188 | Hold; buy to craft |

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
