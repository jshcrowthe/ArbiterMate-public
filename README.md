# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798889603). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Bristle Whisker Catfish | 117 Neutral | - (21%) | 2s 37c (13c, +1723%) | 482 | List now |
| Blue Linen Robe | 113 Horde | - (100%) | 33g 38s (1g 99s, +1572%) | 31 | List now |
| Copper Bracers | 111 Alliance | - (67%) | 14s 0c (1s 5c, +1233%) | 65 | List now |
| Girdle of the Dawn | 113 Horde | - (55%) | 22g 50s (2g 67s, +740%) | 101 | List now |
| Enchanted Lute | 117 Neutral | - (26%) | 1g 0s (11s 91c, +740%) | 71 | List now |
| Elixir of Fire Power | 124 Horde | 83% (61%) | 34s 99c (4s 33c, +708%) | 332 | List now |
| Brown Linen Vest | 110 Alliance | - (84%) | 20s 93c (2s 70c, +675%) | 39 | List now |
| Filet of Redgill | 120 Horde | - (31%) | 95c (13c, +631%) | 392 | List now |
| Greater Mender's Potion | 110 Alliance | - (35%) | 6s 91c (1s 5c, +558%) | 1069 | List now |
| Linen Bandage | 120 Horde | 40% (32%) | 1s 0c (18c, +456%) | 376 | List now |
| Elixir of Minor Force | 114 Horde | 34% (25%) | 1s 93c (36c, +436%) | 3437 | List now |
| Stonescale Oil | 117 Neutral | 82% (65%) | 19s 46c (3s 69c, +427%) | 1037 | List now |
| Boiled Clams | 116 Neutral | - (59%) | 39s 99c (8s 2c, +399%) | 202 | List now |
| Small Leather Ammo Pouch | 110 Alliance | - (24%) | 10s 0c (2s 1c, +398%) | 35 | List now |
| Westfall Stew | 119 Alliance | - (39%) | 11s 88c (2s 39c, +397%) | 61 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 124 Horde | - (100%) | 2s 14c (8g 49s, -100%) | 71 | Hold; buy to craft |
| Embossed Leather Gloves | 124 Horde | - (100%) | 1s 16c (1g 67s, -99%) | 107 | Hold; buy to craft |
| Linen Cloak | 111 Alliance | - (100%) | 29c (12s 72c, -98%) | 22 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | 6% (32%) | 4c (1s 42c, -97%) | 2750 | Hold; buy to craft |
| Arclight Spanner | 110 Alliance | - (100%) | 3s 0c (98s 26c, -97%) | 41 | Hold; buy to craft |
| Golden Scale Bracers | 111 Alliance | - (100%) | 17s 0c (4g 63s, -96%) | 215 | Hold; buy to craft |
| Simple Kilt | 114 Horde | - (100%) | 2s 0c (47s 35c, -96%) | 132 | Hold; buy to craft |
| Elixir of Minor Defense | 117 Neutral | - (100%) | 45c (9s 91c, -95%) | 188 | Hold; buy to craft |
| Copper Chain Belt | 113 Horde | - (100%) | 1s 88c (40s 87c, -95%) | 155 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 40c (41s 89c, -94%) | 43 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (68%) | 1s 79c (28s 43c, -94%) | 149 | Hold; buy to craft |
| Big Bronze Bomb | 119 Alliance | - (62%) | 5s 0c (75s 24c, -93%) | 79 | Hold; buy to craft |
| Green Iron Helm | 111 Alliance | - (100%) | 40s 0c (5g 87s, -93%) | 22 | Hold; buy to craft |
| Brown Linen Robe | 114 Horde | - (84%) | 2s 24c (30s 56c, -93%) | 61 | Hold; buy to craft |
| Embossed Leather Gloves | 113 Horde | - (100%) | 1s 64c (19s 96c, -92%) | 505 | Hold; buy to craft |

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
