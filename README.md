# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798857202). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Simple Kilt | 114 Horde | - (84%) | 12g 52s (51s 15c, +2348%) | 157 | List now |
| First Aid Kit | 117 Neutral | - (99%) | 82s 64c (8s 16c, +913%) | 133 | List now |
| Leather Tourniquet | 113 Horde | - (29%) | 17s 68c (1s 99c, +788%) | 77 | List now |
| Faction Banner | 124 Horde | - (35%) | 23s 33c (2s 76c, +745%) | 29 | List now |
| Iron Buckle | 119 Alliance | 50% (42%) | 24s 48c (3s 3c, +708%) | 245 | List now |
| Rough Sharpening Stone | 113 Horde | 48% (40%) | 65c (9c, +622%) | 704 | List now |
| Rough Copper Vest | 113 Horde | - (60%) | 77s 31c (11s 20c, +590%) | 38 | List now |
| Spicy Smoothie | 120 Horde | - | 70s 74c (10s 73c, +559%) | 23 | List now |
| Iron Oven | 117 Neutral | - (65%) | 2g 42s (39s 65c, +511%) | 210 | List now |
| Silver Skeleton Key | 114 Horde | 71% (61%) | 4s 75c (78c, +509%) | 331 | List now |
| Scorpid Surprise | 114 Horde | - (39%) | 99c (18c, +450%) | 325 | List now |
| Clever Poultice | 110 Alliance | - (23%) | 4s 46c (87c, +413%) | 383 | List now |
| Rockscale Cod | 110 Alliance | 48% (41%) | 40c (8c, +400%) | 1871 | List now |
| Sagefish Delight | 117 Neutral | - (26%) | 37s 25c (7s 61c, +389%) | 125 | List now |
| Draught of Water Walking | 120 Horde | 20% (20%) | 64s 94c (14s 6c, +362%) | 454 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 124 Horde | - (100%) | 2s 14c (10g 12s, -100%) | 77 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | 17% (38%) | 4c (1s 53c, -97%) | 3291 | Hold; buy to craft |
| Arclight Spanner | 110 Alliance | - (100%) | 4s 8c (1g 45s, -97%) | 36 | Hold; buy to craft |
| Golden Scale Bracers | 111 Alliance | - (100%) | 16s 73c (5g 1s, -97%) | 255 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 41c (52s 47c, -95%) | 43 | Hold; buy to craft |
| Big Bronze Bomb | 119 Alliance | - (71%) | 10s 0c (1g 85s, -95%) | 39 | Hold; buy to craft |
| Linen Reagent Bag | 110 Alliance | - (100%) | 6s 4c (88s 48c, -93%) | 61 | Hold; buy to craft |
| Woolen Bag | 110 Alliance | - (60%) | 4s 80c (52s 94c, -91%) | 103 | Hold; buy to craft |
| Gem-studded Leather Belt | 110 Alliance | - (100%) | 69s 99c (6g 46s, -89%) | 36 | Hold; buy to craft |
| Dark Leather Cloak | 110 Alliance | - (100%) | 6s 99c (56s 85c, -88%) | 101 | Hold; buy to craft |
| Fine Leather Pants | 110 Alliance | - (99%) | 31s 98c (1g 97s, -84%) | 31 | Hold; buy to craft |
| Silver Bar | 121 Neutral | - (41%) | 2s 0c (11s 87c, -83%) | 53 | Hold; buy to craft |
| Rough Sharpening Stone | 117 Neutral | - (47%) | 9c (53c, -83%) | 29 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (75%) | 5s 42c (31s 41c, -83%) | 173 | Hold; buy to craft |
| Crimson Silk Pantaloons | 113 Horde | - (100%) | 24s 85c (1g 41s, -82%) | 66 | Hold; buy to craft |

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
