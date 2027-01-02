# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798850005). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| First Aid Kit | 117 Neutral | - (99%) | 82s 64c (8s 16c, +913%) | 142 | List now |
| Rough Sharpening Stone | 113 Horde | 47% (41%) | 68c (7c, +871%) | 731 | List now |
| Draught of Dream Vision | 111 Alliance | - (34%) | 49s 0c (7s 73c, +534%) | 54 | List now |
| Gyrochronatom | 116 Neutral | - (22%) | 80s 0c (12s 84c, +523%) | 79 | List now |
| Enchanted Lute | 119 Alliance | - (53%) | 13s 68c (2s 42c, +465%) | 201 | List now |
| Scorpid Surprise | 114 Horde | - (39%) | 99c (18c, +450%) | 348 | List now |
| Clever Poultice | 110 Alliance | - (23%) | 4s 50c (87c, +417%) | 410 | List now |
| Rockscale Cod | 110 Alliance | 47% (42%) | 40c (8c, +400%) | 1980 | List now |
| Heavy Armor Kit | 113 Horde | 18% (16%) | 37s 64c (7s 86c, +379%) | 285 | List now |
| Light Armor Kit | 123 Alliance | - (32%) | 1s 9c (23c, +374%) | 112 | List now |
| Guardian Cloak | 110 Alliance | - (33%) | 4g 58s (98s 64c, +365%) | 21 | List now |
| Slitherskin Mackerel | 113 Horde | 47% (44%) | 2s 98c (65c, +358%) | 1093 | List now |
| Silver Skeleton Key | 110 Alliance | 35% (31%) | 5s 60c (1s 25c, +348%) | 328 | List now |
| Rough Copper Vest | 113 Horde | - (39%) | 46s 70c (10s 99c, +325%) | 39 | List now |
| Jungle Stew | 117 Neutral | - (52%) | 90s 0c (22s 40c, +302%) | 45 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 124 Horde | - (100%) | 2s 7c (11g 51s, -100%) | 72 | Hold; buy to craft |
| Arclight Spanner | 110 Alliance | - (100%) | 4s 12c (1g 75s, -98%) | 31 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | 17% (40%) | 4c (1s 53c, -97%) | 3507 | Hold; buy to craft |
| Golden Scale Bracers | 111 Alliance | - (100%) | 16s 81c (5g 98s, -97%) | 228 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 44c (58s 48c, -96%) | 41 | Hold; buy to craft |
| Linen Reagent Bag | 110 Alliance | - (100%) | 6s 22c (1g 3s, -94%) | 55 | Hold; buy to craft |
| Woolen Bag | 110 Alliance | - (60%) | 4s 52c (52s 94c, -91%) | 110 | Hold; buy to craft |
| Dark Leather Cloak | 110 Alliance | - (100%) | 6s 82c (56s 85c, -88%) | 108 | Hold; buy to craft |
| Big Bronze Bomb | 119 Alliance | - (71%) | 25s 0c (1g 85s, -87%) | 42 | Hold; buy to craft |
| Strong Anti-Venom | 113 Horde | - (41%) | 1s 55c (10s 33c, -85%) | 55 | Hold; buy to craft |
| Rough Sharpening Stone | 117 Neutral | - | 9c (55c, -84%) | 30 | Hold; buy to craft |
| Crimson Silk Pantaloons | 113 Horde | - (100%) | 24s 85c (1g 45s, -83%) | 68 | Hold; buy to craft |
| Red Linen Bag | 110 Alliance | - (100%) | 4s 34c (24s 11c, -82%) | 261 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (77%) | 5s 89c (31s 94c, -82%) | 181 | Hold; buy to craft |
| Baked Salmon | 117 Neutral | - (100%) | 10s 94c (57s 75c, -81%) | 525 | Hold; buy to craft |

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
