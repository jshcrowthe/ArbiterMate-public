# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798886005). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Bristle Whisker Catfish | 117 Neutral | - (21%) | 2s 37c (10c, +2270%) | 488 | List now |
| Copper Bracers | 111 Alliance | - (67%) | 14s 0c (1s 5c, +1233%) | 67 | List now |
| Small Leather Ammo Pouch | 110 Alliance | - (24%) | 14s 50c (1s 26c, +1051%) | 33 | List now |
| Elixir of Fire Power | 124 Horde | 80% (61%) | 45s 35c (4s 33c, +947%) | 340 | List now |
| Smoked Bear Meat | 113 Horde | 48% (35%) | 7s 89c (78c, +912%) | 1044 | List now |
| Strider Stew | 124 Horde | - (43%) | 10s 49c (1s 17c, +797%) | 256 | List now |
| Enchanted Lute | 117 Neutral | - (26%) | 1g 0s (11s 91c, +740%) | 73 | List now |
| Elixir of Minor Force | 114 Horde | 33% (25%) | 2s 74c (36c, +661%) | 3526 | List now |
| Filet of Redgill | 120 Horde | - (31%) | 95c (13c, +631%) | 402 | List now |
| Mithril Gyro-Shot | 123 Alliance | - (21%) | 65c (9c, +622%) | 14303 | List now |
| Blackmouth Oil | 119 Alliance | - (87%) | 22s 28c (3s 17c, +603%) | 676 | List now |
| Linen Bandage | 120 Horde | 42% (33%) | 1s 0c (15c, +567%) | 374 | List now |
| Greater Mender's Potion | 110 Alliance | - (35%) | 6s 91c (1s 5c, +558%) | 1096 | List now |
| Blue Linen Robe | 113 Horde | - (100%) | 12g 58s (2g 3s, +518%) | 31 | List now |
| Sulfuric Acid | 119 Alliance | 37% (29%) | 40s 52c (6s 82c, +494%) | 340 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 124 Horde | - (100%) | 2s 16c (8g 64s, -100%) | 71 | Hold; buy to craft |
| Embossed Leather Gloves | 124 Horde | - (100%) | 1s 22c (1g 90s, -99%) | 97 | Hold; buy to craft |
| Linen Cloak | 111 Alliance | - (100%) | 26c (13s 42c, -98%) | 22 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | 6% (32%) | 4c (1s 42c, -97%) | 2815 | Hold; buy to craft |
| Arclight Spanner | 110 Alliance | - (100%) | 3s 0c (98s 26c, -97%) | 42 | Hold; buy to craft |
| Simple Kilt | 114 Horde | - (100%) | 2s 0c (47s 35c, -96%) | 135 | Hold; buy to craft |
| Copper Chain Belt | 113 Horde | - (100%) | 1s 88c (40s 87c, -95%) | 159 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 40c (41s 89c, -94%) | 44 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (68%) | 1s 79c (28s 43c, -94%) | 153 | Hold; buy to craft |
| Big Bronze Bomb | 119 Alliance | - (62%) | 5s 0c (75s 24c, -93%) | 81 | Hold; buy to craft |
| Green Iron Helm | 111 Alliance | - (100%) | 40s 0c (5g 87s, -93%) | 23 | Hold; buy to craft |
| Brown Linen Robe | 114 Horde | - (89%) | 2s 24c (31s 13c, -93%) | 61 | Hold; buy to craft |
| Embossed Leather Gloves | 113 Horde | - (100%) | 1s 63c (20s 7c, -92%) | 514 | Hold; buy to craft |
| Gem-studded Leather Belt | 110 Alliance | - (100%) | 84s 26c (8g 26s, -90%) | 42 | Hold; buy to craft |
| Lesser Magic Wand | 114 Horde | - (100%) | 1s 72c (15s 52c, -89%) | 269 | Hold; buy to craft |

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
