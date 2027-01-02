# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798864406). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Simple Kilt | 114 Horde | - (84%) | 12g 52s (51s 15c, +2348%) | 148 | List now |
| Mote of Magic | 119 Alliance | 64% (53%) | 50c (3c, +1567%) | 338 | List now |
| Iron Buckle | 119 Alliance | 52% (42%) | 49s 99c (3s 3c, +1550%) | 230 | List now |
| Small Leather Ammo Pouch | 110 Alliance | - (24%) | 14s 50c (1s 26c, +1051%) | 39 | List now |
| Leather Tourniquet | 113 Horde | - (29%) | 17s 68c (1s 99c, +788%) | 73 | List now |
| Faction Banner | 124 Horde | - (35%) | 23s 33c (2s 76c, +745%) | 28 | List now |
| Lesser Mana Oil | 117 Neutral | - (64%) | 2g 15s (26s 77c, +705%) | 50 | List now |
| Mithril Gyro-Shot | 123 Alliance | - (21%) | 65c (9c, +622%) | 16903 | List now |
| Girdle of the Dawn | 110 Alliance | - (73%) | 26g 12s (3g 69s, +608%) | 23 | List now |
| Rough Copper Vest | 113 Horde | - (60%) | 77s 31c (11s 20c, +590%) | 36 | List now |
| Hot Lion Chops | 116 Neutral | - | 15s 49c (2s 30c, +573%) | 33 | List now |
| Rough Sharpening Stone | 113 Horde | 52% (40%) | 60c (9c, +567%) | 661 | List now |
| Linen Bandage | 110 Alliance | 32% (27%) | 75c (12c, +525%) | 2896 | List now |
| Scorpid Surprise | 114 Horde | - (39%) | 99c (18c, +450%) | 305 | List now |
| Rockscale Cod | 110 Alliance | 50% (40%) | 41c (8c, +412%) | 1758 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 124 Horde | - (100%) | 2s 14c (9g 72s, -100%) | 75 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | 12% (36%) | 4c (1s 50c, -97%) | 3140 | Hold; buy to craft |
| Arclight Spanner | 110 Alliance | - (100%) | 4s 8c (1g 45s, -97%) | 33 | Hold; buy to craft |
| Golden Scale Bracers | 111 Alliance | - (100%) | 16s 89c (4g 82s, -96%) | 250 | Hold; buy to craft |
| Big Bronze Bomb | 119 Alliance | - (68%) | 8s 33c (1g 81s, -95%) | 38 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 40c (49s 92c, -95%) | 43 | Hold; buy to craft |
| Linen Reagent Bag | 110 Alliance | - (100%) | 6s 3c (81s 77c, -93%) | 63 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (71%) | 2s 29c (30s 77c, -93%) | 166 | Hold; buy to craft |
| Lesser Magic Wand | 114 Horde | 100% (100%) | 1s 54c (16s 42c, -91%) | 298 | Hold; buy to craft |
| Dark Leather Cloak | 110 Alliance | - (100%) | 6s 99c (56s 85c, -88%) | 95 | Hold; buy to craft |
| Red Linen Bag | 110 Alliance | - (100%) | 3s 10c (23s 79c, -87%) | 233 | Hold; buy to craft |
| Incense Candle | 110 Alliance | - (72%) | 5c (36c, -86%) | 210 | Hold; buy to craft |
| Linen Cloak | 110 Alliance | - (60%) | 30c (1s 88c, -84%) | 50 | Hold; buy to craft |
| Rough Sharpening Stone | 117 Neutral | - (47%) | 9c (53c, -83%) | 28 | Hold; buy to craft |
| Crimson Silk Pantaloons | 113 Horde | - (100%) | 24s 85c (1g 41s, -82%) | 62 | Hold; buy to craft |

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
