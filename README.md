# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1796787209). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Linen Bandage | 117 Neutral | 70% (70%) | 7s 75c (71c, +992%) | 154 | List now |
| SAF-T Dynamite | 124 Horde | 69% (69%) | 9s 95c (1s 14c, +773%) | 183 | List now |
| Rockscale Cod | 117 Neutral | 45% (45%) | 79c (10c, +690%) | 595 | List now |
| Nature Protection Potion | 120 Horde | 34% (34%) | 25s 0c (3s 41c, +633%) | 143 | List now |
| Swim Speed Potion | 114 Horde | 61% (61%) | 5s 60c (77c, +627%) | 552 | List now |
| Elixir of Lesser Defense | 121 Neutral | - | 7s 24c (1s 11c, +552%) | 22 | List now |
| Light Armor Kit | 113 Horde | 52% (52%) | 97c (15c, +547%) | 658 | List now |
| Dreamless Sleep Potion | 113 Horde | 41% (41%) | 19s 16c (3s 13c, +512%) | 470 | List now |
| Spotted Yellowtail | 120 Horde | 34% (34%) | 9s 0c (1s 57c, +473%) | 561 | List now |
| Silver Skeleton Key | 119 Alliance | 27% (27%) | 3s 62c (64c, +466%) | 65 | List now |
| Target Dummy | 114 Horde | 59% (59%) | 44s 98c (8s 87c, +407%) | 69 | List now |
| Potion of Beast Slaying | 124 Horde | 37% (37%) | 2g 0s (41s 34c, +384%) | 217 | List now |
| Draught of Detect Lesser Invisibility | 114 Horde | 93% (93%) | 14s 90c (3s 14c, +375%) | 59 | List now |
| Practice Lock | 113 Horde | 39% (39%) | 8s 0c (1s 83c, +337%) | 50 | List now |
| Explosive Sheep | 113 Horde | 24% (24%) | 69s 69c (16s 5c, +334%) | 168 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Heavy Linen Gloves | 113 Horde | 100% (100%) | 2s 99c (1g 26s, -98%) | 202 | Hold; buy to craft |
| Rough Copper Vest | 111 Alliance | 100% (100%) | 1s 65c (65s 77c, -97%) | 39 | Hold; buy to craft |
| Fine Leather Tunic | 114 Horde | 100% (100%) | 6s 70c (2g 57s, -97%) | 40 | Hold; buy to craft |
| Heavy Leather Ammo Pouch | 110 Alliance | 100% (100%) | 10s 13c (2g 93s, -97%) | 35 | Hold; buy to craft |
| Silver Rod | 110 Alliance | 100% (100%) | 9s 96c (2g 85s, -97%) | 36 | Hold; buy to craft |
| Linen Boots | 111 Alliance | 100% (100%) | 2s 68c (52s 52c, -95%) | 67 | Hold; buy to craft |
| Embossed Leather Gloves | 111 Alliance | 100% (100%) | 1s 50c (28s 76c, -95%) | 534 | Hold; buy to craft |
| Handstitched Leather Vest | 123 Alliance | 100% (100%) | 3s 18c (42s 57c, -93%) | 25 | Hold; buy to craft |
| Simple Kilt | 110 Alliance | 100% (100%) | 2s 0c (20s 79c, -90%) | 113 | Hold; buy to craft |
| Heavy Quiver | 110 Alliance | 100% (100%) | 19s 74c (2g 2s, -90%) | 55 | Hold; buy to craft |
| Copper Chain Belt | 110 Alliance | 100% (100%) | 2s 1c (18s 22c, -89%) | 259 | Hold; buy to craft |
| Heavy Linen Gloves | 111 Alliance | 100% (100%) | 1s 92c (14s 30c, -87%) | 161 | Hold; buy to craft |
| Brown Linen Robe | 111 Alliance | 100% (100%) | 2s 59c (16s 93c, -85%) | 71 | Hold; buy to craft |
| Rough Weightstone | 110 Alliance | 49% (49%) | 10c (45c, -78%) | 150 | Hold; buy to craft |
| Spidersilk Boots | 114 Horde | 100% (100%) | 79s 84c (3g 56s, -78%) | 42 | Hold; buy to craft |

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
