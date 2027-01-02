# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798853606). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Rough Copper Vest | 113 Horde | - (39%) | 1g 99s (10s 99c, +1719%) | 38 | List now |
| First Aid Kit | 117 Neutral | - (99%) | 82s 64c (8s 16c, +913%) | 138 | List now |
| Iron Oven | 117 Neutral | - (48%) | 3g 67s (39s 15c, +839%) | 211 | List now |
| Leather Tourniquet | 113 Horde | - (29%) | 17s 68c (1s 99c, +788%) | 80 | List now |
| Silver Skeleton Key | 114 Horde | 73% (62%) | 6s 31c (77c, +719%) | 341 | List now |
| Rough Sharpening Stone | 113 Horde | 47% (40%) | 65c (9c, +622%) | 727 | List now |
| Spicy Smoothie | 120 Horde | - | 70s 74c (10s 73c, +559%) | 24 | List now |
| Scorpid Surprise | 114 Horde | - (39%) | 99c (18c, +450%) | 336 | List now |
| Clever Poultice | 110 Alliance | - (23%) | 4s 50c (87c, +417%) | 396 | List now |
| Rockscale Cod | 110 Alliance | 49% (42%) | 40c (8c, +400%) | 1914 | List now |
| Heavy Armor Kit | 113 Horde | 18% (16%) | 37s 64c (7s 86c, +379%) | 275 | List now |
| Light Armor Kit | 123 Alliance | - (32%) | 1s 9c (23c, +374%) | 108 | List now |
| Slitherskin Mackerel | 113 Horde | 48% (44%) | 3s 6c (65c, +371%) | 1057 | List now |
| Rage Potion | 114 Horde | 40% (35%) | 2s 9c (46c, +354%) | 574 | List now |
| Minor Troll's Blood Elixir | 111 Alliance | 62% (55%) | 3s 69c (82c, +350%) | 690 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 124 Horde | - (100%) | 2s 10c (11g 51s, -100%) | 70 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | 17% (40%) | 4c (1s 53c, -97%) | 3390 | Hold; buy to craft |
| Arclight Spanner | 110 Alliance | - (100%) | 4s 8c (1g 45s, -97%) | 37 | Hold; buy to craft |
| Golden Scale Bracers | 111 Alliance | - (100%) | 16s 80c (5g 92s, -97%) | 222 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 43c (57s 38c, -96%) | 41 | Hold; buy to craft |
| Big Bronze Bomb | 119 Alliance | - (71%) | 10s 0c (1g 85s, -95%) | 41 | Hold; buy to craft |
| Linen Reagent Bag | 110 Alliance | - (100%) | 6s 22c (1g 3s, -94%) | 54 | Hold; buy to craft |
| Woolen Bag | 110 Alliance | - (60%) | 4s 80c (52s 94c, -91%) | 106 | Hold; buy to craft |
| Gem-studded Leather Belt | 110 Alliance | - (100%) | 69s 99c (6g 46s, -89%) | 37 | Hold; buy to craft |
| Dark Leather Cloak | 110 Alliance | - (100%) | 6s 82c (56s 85c, -88%) | 104 | Hold; buy to craft |
| Fine Leather Pants | 110 Alliance | - (100%) | 31s 98c (2g 26s, -86%) | 27 | Hold; buy to craft |
| Rough Sharpening Stone | 117 Neutral | - | 9c (55c, -84%) | 29 | Hold; buy to craft |
| Silver Bar | 121 Neutral | - (41%) | 2s 0c (11s 87c, -83%) | 55 | Hold; buy to craft |
| Crimson Silk Pantaloons | 113 Horde | - (100%) | 24s 85c (1g 41s, -82%) | 68 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (77%) | 5s 89c (31s 94c, -82%) | 175 | Hold; buy to craft |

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
