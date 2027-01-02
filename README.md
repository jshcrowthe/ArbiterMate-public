# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798893207). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Bristle Whisker Catfish | 117 Neutral | - (21%) | 2s 37c (13c, +1723%) | 470 | List now |
| Copper Bracers | 111 Alliance | - (67%) | 14s 0c (1s 5c, +1233%) | 64 | List now |
| Blue Linen Robe | 113 Horde | - (100%) | 20g 6s (1g 92s, +942%) | 32 | List now |
| Brown Linen Vest | 110 Alliance | - (84%) | 25s 84c (2s 70c, +857%) | 38 | List now |
| Girdle of the Dawn | 113 Horde | - (55%) | 22g 50s (2g 67s, +740%) | 99 | List now |
| Elixir of Fire Power | 124 Horde | 83% (61%) | 34s 99c (4s 33c, +708%) | 324 | List now |
| Enchanted Lute | 117 Neutral | - (25%) | 95s 0c (12s 57c, +656%) | 70 | List now |
| Greater Mender's Potion | 110 Alliance | - (35%) | 6s 91c (1s 5c, +558%) | 1043 | List now |
| Thorium Widget | 119 Alliance | - (27%) | 4g 10s (72s 27c, +467%) | 207 | List now |
| Linen Bandage | 120 Horde | 42% (32%) | 1s 0c (18c, +456%) | 367 | List now |
| Linen Cloak | 114 Horde | - (100%) | 71s 96c (13s 52c, +432%) | 24 | List now |
| Small Leather Ammo Pouch | 110 Alliance | - (24%) | 10s 0c (2s 1c, +398%) | 34 | List now |
| Westfall Stew | 119 Alliance | - (39%) | 11s 88c (2s 39c, +397%) | 60 | List now |
| Rough Sharpening Stone | 119 Alliance | 59% (42%) | 52c (11c, +373%) | 588 | List now |
| Toughened Leather Gloves | 113 Horde | - (75%) | 17g 23s (3g 89s, +343%) | 29 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 124 Horde | - (100%) | 2s 9c (8g 14s, -100%) | 72 | Hold; buy to craft |
| Embossed Leather Gloves | 124 Horde | - (100%) | 1s 9c (1g 60s, -99%) | 109 | Hold; buy to craft |
| Linen Cloak | 111 Alliance | - (100%) | 29c (12s 72c, -98%) | 22 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | 6% (31%) | 4c (1s 41c, -97%) | 2692 | Hold; buy to craft |
| Arclight Spanner | 110 Alliance | - (100%) | 3s 0c (90s 64c, -97%) | 44 | Hold; buy to craft |
| Golden Scale Bracers | 111 Alliance | - (100%) | 17s 0c (4g 63s, -96%) | 210 | Hold; buy to craft |
| Simple Kilt | 114 Horde | - (100%) | 2s 0c (47s 35c, -96%) | 129 | Hold; buy to craft |
| Elixir of Minor Defense | 117 Neutral | - (100%) | 45c (9s 91c, -95%) | 184 | Hold; buy to craft |
| Copper Chain Belt | 113 Horde | - (100%) | 1s 88c (40s 87c, -95%) | 152 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 40c (41s 34c, -94%) | 42 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (65%) | 1s 74c (26s 62c, -93%) | 156 | Hold; buy to craft |
| Big Bronze Bomb | 119 Alliance | - (62%) | 5s 0c (75s 24c, -93%) | 77 | Hold; buy to craft |
| Green Iron Helm | 111 Alliance | - (100%) | 40s 0c (5g 87s, -93%) | 22 | Hold; buy to craft |
| Brown Linen Robe | 114 Horde | - (84%) | 2s 24c (30s 56c, -93%) | 59 | Hold; buy to craft |
| Embossed Leather Gloves | 113 Horde | - (100%) | 1s 69c (19s 53c, -91%) | 505 | Hold; buy to craft |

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
