# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798868005). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Copper Chain Belt | 113 Horde | - (100%) | 12g 51s (42s 60c, +2838%) | 175 | List now |
| Simple Kilt | 114 Horde | - (84%) | 12g 52s (51s 15c, +2348%) | 143 | List now |
| Spidersilk Boots | 114 Horde | - (36%) | 21g 10s (1g 14s, +1745%) | 44 | List now |
| Mote of Magic | 119 Alliance | - (53%) | 50c (3c, +1567%) | 328 | List now |
| Iron Buckle | 119 Alliance | 54% (42%) | 49s 99c (3s 3c, +1550%) | 223 | List now |
| Small Leather Ammo Pouch | 110 Alliance | - (24%) | 14s 50c (1s 26c, +1051%) | 37 | List now |
| Leather Tourniquet | 113 Horde | - (29%) | 17s 68c (1s 99c, +788%) | 71 | List now |
| Trapper's Workbench | 111 Alliance | - (30%) | 99s 5c (11s 57c, +756%) | 27 | List now |
| Faction Banner | 124 Horde | - (35%) | 23s 33c (2s 76c, +745%) | 27 | List now |
| Iron Bar | 116 Neutral | 74% (60%) | 59s 30c (7s 8c, +738%) | 826 | List now |
| Mithril Gyro-Shot | 123 Alliance | - (21%) | 65c (9c, +622%) | 16406 | List now |
| Girdle of the Dawn | 110 Alliance | - (73%) | 26g 12s (3g 69s, +608%) | 22 | List now |
| Rough Copper Vest | 113 Horde | - (60%) | 77s 31c (11s 20c, +590%) | 35 | List now |
| Rough Sharpening Stone | 113 Horde | 54% (40%) | 60c (9c, +567%) | 642 | List now |
| Linen Bandage | 110 Alliance | 33% (27%) | 75c (12c, +525%) | 2811 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 124 Horde | - (100%) | 2s 14c (9g 19s, -100%) | 77 | Hold; buy to craft |
| Embossed Leather Gloves | 124 Horde | - (100%) | 2s 48c (2g 33s, -99%) | 90 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | 7% (35%) | 4c (1s 46c, -97%) | 3144 | Hold; buy to craft |
| Arclight Spanner | 110 Alliance | - (100%) | 3s 58c (1g 20s, -97%) | 40 | Hold; buy to craft |
| Golden Scale Bracers | 111 Alliance | - (100%) | 16s 89c (4g 82s, -96%) | 243 | Hold; buy to craft |
| Big Bronze Bomb | 119 Alliance | - (65%) | 5s 12c (1g 7s, -95%) | 64 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 40c (43s 63c, -94%) | 48 | Hold; buy to craft |
| Brown Linen Robe | 114 Horde | - (89%) | 2s 24c (31s 13c, -93%) | 70 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (71%) | 2s 29c (30s 77c, -93%) | 161 | Hold; buy to craft |
| Linen Reagent Bag | 110 Alliance | - (97%) | 6s 13c (75s 35c, -92%) | 66 | Hold; buy to craft |
| Lesser Magic Wand | 114 Horde | 100% (100%) | 1s 57c (15s 97c, -90%) | 299 | Hold; buy to craft |
| Red Linen Bag | 110 Alliance | - (100%) | 3s 10c (23s 79c, -87%) | 227 | Hold; buy to craft |
| Incense Candle | 110 Alliance | - (72%) | 5c (36c, -86%) | 204 | Hold; buy to craft |
| Linen Cloak | 110 Alliance | - (60%) | 30c (1s 88c, -84%) | 49 | Hold; buy to craft |
| Rough Sharpening Stone | 117 Neutral | - (47%) | 9c (53c, -83%) | 27 | Hold; buy to craft |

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
