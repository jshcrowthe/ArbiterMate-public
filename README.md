# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798860828). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Simple Kilt | 114 Horde | - (84%) | 12g 52s (51s 15c, +2348%) | 152 | List now |
| Iron Buckle | 119 Alliance | 50% (42%) | 49s 99c (3s 3c, +1550%) | 237 | List now |
| First Aid Kit | 117 Neutral | - (99%) | 76s 47c (8s 16c, +837%) | 129 | List now |
| Leather Tourniquet | 113 Horde | - (29%) | 17s 68c (1s 99c, +788%) | 75 | List now |
| Faction Banner | 124 Horde | - (35%) | 23s 33c (2s 76c, +745%) | 28 | List now |
| Rough Sharpening Stone | 113 Horde | 50% (40%) | 65c (9c, +622%) | 682 | List now |
| Rough Copper Vest | 113 Horde | - (60%) | 77s 31c (11s 20c, +590%) | 37 | List now |
| Hot Lion Chops | 116 Neutral | - | 15s 49c (2s 30c, +573%) | 34 | List now |
| Spicy Smoothie | 120 Horde | - | 70s 74c (10s 73c, +559%) | 22 | List now |
| Silver Skeleton Key | 114 Horde | 71% (61%) | 4s 62c (78c, +492%) | 320 | List now |
| Cured Heavy Hide | 116 Neutral | - (25%) | 95s 0c (16s 42c, +479%) | 160 | List now |
| Scorpid Surprise | 114 Horde | - (39%) | 99c (18c, +450%) | 315 | List now |
| Iron Oven | 117 Neutral | - (62%) | 2g 14s (39s 69c, +440%) | 205 | List now |
| Rockscale Cod | 110 Alliance | 48% (40%) | 40c (8c, +400%) | 1813 | List now |
| Sagefish Delight | 117 Neutral | - (26%) | 37s 25c (7s 61c, +389%) | 121 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 124 Horde | - (100%) | 2s 14c (10g 12s, -100%) | 74 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | 16% (37%) | 4c (1s 51c, -97%) | 3230 | Hold; buy to craft |
| Arclight Spanner | 110 Alliance | - (100%) | 4s 8c (1g 45s, -97%) | 34 | Hold; buy to craft |
| Golden Scale Bracers | 111 Alliance | - (100%) | 16s 89c (4g 82s, -96%) | 258 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 40c (49s 92c, -95%) | 44 | Hold; buy to craft |
| Big Bronze Bomb | 119 Alliance | - (71%) | 10s 0c (1g 85s, -95%) | 38 | Hold; buy to craft |
| Linen Reagent Bag | 110 Alliance | - (100%) | 6s 3c (81s 77c, -93%) | 64 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (71%) | 2s 29c (30s 77c, -93%) | 171 | Hold; buy to craft |
| Dark Leather Cloak | 110 Alliance | - (100%) | 6s 99c (56s 85c, -88%) | 97 | Hold; buy to craft |
| Incense Candle | 110 Alliance | - (60%) | 5c (39c, -87%) | 201 | Hold; buy to craft |
| Silver Bar | 121 Neutral | - (41%) | 2s 0c (11s 87c, -83%) | 52 | Hold; buy to craft |
| Red Linen Bag | 110 Alliance | - (100%) | 4s 2c (23s 79c, -83%) | 241 | Hold; buy to craft |
| Rough Sharpening Stone | 117 Neutral | - (47%) | 9c (53c, -83%) | 28 | Hold; buy to craft |
| Crimson Silk Pantaloons | 113 Horde | - (100%) | 24s 85c (1g 41s, -82%) | 64 | Hold; buy to craft |
| Fine Leather Pants | 110 Alliance | - (95%) | 31s 98c (1g 72s, -81%) | 35 | Hold; buy to craft |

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
