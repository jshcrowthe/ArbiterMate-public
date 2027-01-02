# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798875208). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Simple Kilt | 114 Horde | - (84%) | 12g 52s (51s 15c, +2348%) | 135 | List now |
| Iron Buckle | 119 Alliance | 58% (44%) | 39s 99c (3s 10c, +1190%) | 213 | List now |
| Small Leather Ammo Pouch | 110 Alliance | - (24%) | 14s 50c (1s 26c, +1051%) | 35 | List now |
| Rough Grinding Stone | 120 Horde | 45% (35%) | 90c (8c, +1025%) | 381 | List now |
| Leather Tourniquet | 113 Horde | - (29%) | 17s 68c (1s 99c, +788%) | 67 | List now |
| Trapper's Workbench | 111 Alliance | - (30%) | 99s 5c (11s 57c, +756%) | 25 | List now |
| Faction Banner | 124 Horde | - (35%) | 23s 33c (2s 76c, +745%) | 25 | List now |
| Enchanted Lute | 117 Neutral | - (26%) | 1g 0s (11s 91c, +740%) | 79 | List now |
| Filet of Redgill | 120 Horde | - (31%) | 95c (13c, +631%) | 436 | List now |
| Mithril Gyro-Shot | 123 Alliance | - (21%) | 65c (9c, +622%) | 15495 | List now |
| Rough Sharpening Stone | 113 Horde | - (40%) | 57c (9c, +533%) | 607 | List now |
| Iron Bar | 116 Neutral | 76% (60%) | 38s 83c (7s 8c, +448%) | 780 | List now |
| Boiled Clams | 116 Neutral | - (59%) | 39s 99c (8s 2c, +399%) | 225 | List now |
| Westfall Stew | 119 Alliance | - (39%) | 11s 91c (2s 39c, +398%) | 68 | List now |
| Copper Bracers | 111 Alliance | - (67%) | 5s 10c (1s 5c, +386%) | 73 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 124 Horde | - (100%) | 2s 17c (8g 86s, -100%) | 75 | Hold; buy to craft |
| Embossed Leather Gloves | 124 Horde | - (100%) | 2s 48c (2g 33s, -99%) | 85 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | 6% (34%) | 4c (1s 43c, -97%) | 3029 | Hold; buy to craft |
| Arclight Spanner | 110 Alliance | - (100%) | 3s 31c (1g 5s, -97%) | 43 | Hold; buy to craft |
| Golden Scale Bracers | 111 Alliance | - (100%) | 16s 93c (4g 82s, -96%) | 229 | Hold; buy to craft |
| Copper Chain Belt | 113 Horde | - (100%) | 1s 88c (40s 87c, -95%) | 173 | Hold; buy to craft |
| Big Bronze Bomb | 119 Alliance | - (65%) | 5s 0c (1g 7s, -95%) | 60 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 40c (43s 63c, -94%) | 45 | Hold; buy to craft |
| Embossed Leather Gloves | 113 Horde | - (100%) | 1s 43c (22s 51c, -94%) | 491 | Hold; buy to craft |
| Brown Linen Robe | 114 Horde | - (89%) | 2s 24c (31s 13c, -93%) | 66 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (71%) | 2s 29c (30s 77c, -93%) | 152 | Hold; buy to craft |
| Woolen Bag | 110 Alliance | - (58%) | 4s 0c (42s 51c, -91%) | 113 | Hold; buy to craft |
| Lesser Magic Wand | 114 Horde | - (100%) | 1s 58c (15s 97c, -90%) | 282 | Hold; buy to craft |
| Linen Reagent Bag | 110 Alliance | - (89%) | 6s 27c (60s 87c, -90%) | 79 | Hold; buy to craft |
| Incense Candle | 119 Alliance | - (24%) | 5c (40c, -88%) | 63 | Hold; buy to craft |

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
