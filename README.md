# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1796783599). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Rockscale Cod | 117 Neutral | 45% (45%) | 79c (10c, +690%) | 595 | List now |
| Nature Protection Potion | 120 Horde | 34% (34%) | 25s 0c (3s 41c, +633%) | 143 | List now |
| Silver Skeleton Key | 119 Alliance | 27% (27%) | 3s 62c (64c, +466%) | 65 | List now |
| Target Dummy | 114 Horde | 59% (59%) | 44s 98c (8s 87c, +407%) | 69 | List now |
| Rough Bronze Leggings | 110 Alliance | 75% (75%) | 6g 31s (1g 34s, +371%) | 235 | List now |
| Practice Lock | 113 Horde | 39% (39%) | 8s 0c (1s 83c, +337%) | 50 | List now |
| Elixir of Defense | 120 Horde | 30% (30%) | 20s 13c (4s 64c, +334%) | 136 | List now |
| Copper Chain Pants | 110 Alliance | 100% (100%) | 2g 83s (65s 55c, +333%) | 173 | List now |
| Redridge Goulash | 123 Alliance | - | 17s 50c (4s 14c, +323%) | 36 | List now |
| Fire Oil | 116 Neutral | - | 3s 95c (98c, +303%) | 335 | List now |
| Elixir of Minor Defense | 123 Alliance | 21% (21%) | 19c (5c, +280%) | 656 | List now |
| Major Discolored Healing Potion | 124 Horde | 25% (25%) | 1g 0s (26s 52c, +278%) | 201 | List now |
| Elixir of Ferocity | 123 Alliance | 34% (34%) | 4g 68s (1g 25s, +272%) | 55 | List now |
| Spotted Yellowtail | 120 Horde | 34% (34%) | 5s 80c (1s 57c, +269%) | 561 | List now |
| Medium Leather | 121 Neutral | 87% (87%) | 4s 90c (1s 36c, +260%) | 498 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 110 Alliance | 100% (100%) | 4s 43c (10g 66s, -100%) | 216 | Hold; buy to craft |
| Heavy Linen Gloves | 113 Horde | 100% (100%) | 2s 98c (1g 37s, -98%) | 185 | Hold; buy to craft |
| Fine Leather Tunic | 114 Horde | 100% (100%) | 6s 50c (2g 78s, -98%) | 37 | Hold; buy to craft |
| Rough Copper Vest | 111 Alliance | 100% (100%) | 1s 66c (65s 77c, -97%) | 39 | Hold; buy to craft |
| Heavy Leather Ammo Pouch | 110 Alliance | 100% (100%) | 10s 0c (3g 91s, -97%) | 26 | Hold; buy to craft |
| Silver Rod | 110 Alliance | 100% (100%) | 9s 97c (3g 40s, -97%) | 30 | Hold; buy to craft |
| Embossed Leather Gloves | 111 Alliance | 100% (100%) | 1s 50c (33s 14c, -95%) | 460 | Hold; buy to craft |
| Linen Boots | 111 Alliance | 100% (100%) | 2s 99c (54s 86c, -95%) | 64 | Hold; buy to craft |
| Handstitched Leather Vest | 123 Alliance | 100% (100%) | 3s 15c (42s 57c, -93%) | 25 | Hold; buy to craft |
| Runed Copper Gauntlets | 111 Alliance | 100% (100%) | 2s 50c (27s 32c, -91%) | 40 | Hold; buy to craft |
| Simple Kilt | 110 Alliance | 100% (100%) | 2s 0c (20s 79c, -90%) | 113 | Hold; buy to craft |
| Heavy Quiver | 110 Alliance | 100% (100%) | 19s 74c (2g 2s, -90%) | 55 | Hold; buy to craft |
| Copper Chain Belt | 110 Alliance | 100% (100%) | 2s 1c (18s 22c, -89%) | 259 | Hold; buy to craft |
| Heavy Linen Gloves | 111 Alliance | 100% (100%) | 1s 93c (14s 30c, -87%) | 161 | Hold; buy to craft |
| Brown Linen Robe | 111 Alliance | 100% (100%) | 2s 59c (16s 93c, -85%) | 71 | Hold; buy to craft |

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
