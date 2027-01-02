# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798878828). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Small Leather Ammo Pouch | 110 Alliance | - (24%) | 14s 50c (1s 26c, +1051%) | 34 | List now |
| Rough Grinding Stone | 120 Horde | 47% (35%) | 90c (8c, +1025%) | 370 | List now |
| Iron Buckle | 119 Alliance | 58% (43%) | 30s 90c (3s 12c, +890%) | 208 | List now |
| Simple Kilt | 114 Horde | - (100%) | 4g 36s (47s 77c, +815%) | 141 | List now |
| Faction Banner | 124 Horde | - (35%) | 23s 33c (2s 76c, +745%) | 25 | List now |
| Enchanted Lute | 117 Neutral | - (26%) | 1g 0s (11s 91c, +740%) | 77 | List now |
| Elixir of Minor Force | 114 Horde | 32% (25%) | 2s 64c (36c, +633%) | 3713 | List now |
| Filet of Redgill | 120 Horde | - (31%) | 95c (13c, +631%) | 424 | List now |
| Mithril Gyro-Shot | 123 Alliance | - (21%) | 65c (9c, +622%) | 15076 | List now |
| Smoked Bear Meat | 113 Horde | 45% (35%) | 4s 56c (78c, +485%) | 1100 | List now |
| Blue Linen Robe | 113 Horde | - (100%) | 11g 19s (2g 3s, +450%) | 33 | List now |
| Iron Bar | 116 Neutral | 79% (60%) | 38s 83c (7s 8c, +448%) | 759 | List now |
| Boiled Clams | 116 Neutral | - (59%) | 39s 99c (8s 2c, +399%) | 219 | List now |
| Westfall Stew | 119 Alliance | - (39%) | 11s 91c (2s 39c, +398%) | 66 | List now |
| Copper Bracers | 111 Alliance | - (67%) | 5s 10c (1s 5c, +386%) | 71 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 124 Horde | - (100%) | 2s 17c (8g 64s, -100%) | 75 | Hold; buy to craft |
| Embossed Leather Gloves | 124 Horde | - (100%) | 2s 48c (2g 33s, -99%) | 83 | Hold; buy to craft |
| Linen Cloak | 111 Alliance | - (100%) | 26c (13s 42c, -98%) | 23 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | 6% (34%) | 4c (1s 43c, -97%) | 2947 | Hold; buy to craft |
| Arclight Spanner | 110 Alliance | - (100%) | 3s 0c (99s 66c, -97%) | 44 | Hold; buy to craft |
| Golden Scale Bracers | 111 Alliance | - (100%) | 16s 94c (4g 82s, -96%) | 223 | Hold; buy to craft |
| Copper Chain Belt | 113 Horde | - (100%) | 1s 88c (40s 87c, -95%) | 168 | Hold; buy to craft |
| Big Bronze Bomb | 119 Alliance | - (65%) | 5s 0c (1g 7s, -95%) | 58 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 40c (41s 89c, -94%) | 46 | Hold; buy to craft |
| Green Iron Helm | 111 Alliance | - (100%) | 40s 0c (6g 35s, -94%) | 22 | Hold; buy to craft |
| Embossed Leather Gloves | 113 Horde | - (100%) | 1s 46c (22s 24c, -93%) | 485 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (68%) | 1s 95c (28s 43c, -93%) | 161 | Hold; buy to craft |
| Brown Linen Robe | 114 Horde | - (89%) | 2s 24c (31s 13c, -93%) | 64 | Hold; buy to craft |
| Woolen Bag | 110 Alliance | - (55%) | 4s 0c (40s 77c, -90%) | 115 | Hold; buy to craft |
| Lesser Magic Wand | 114 Horde | - (100%) | 1s 58c (15s 97c, -90%) | 274 | Hold; buy to craft |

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
