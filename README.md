# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1796776404). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Tooled Leather Crown | 111 Alliance | - | 21g 74s (2g 9s, +938%) | 56 | List now |
| Rainbow Fin Albacore | 111 Alliance | 63% (63%) | 64c (7c, +814%) | 1080 | List now |
| Practice Lock | 113 Horde | 43% (43%) | 8s 0c (98c, +716%) | 44 | List now |
| Goretusk Liver Pie | 110 Alliance | 34% (34%) | 6s 28c (1s 8c, +481%) | 180 | List now |
| Silver Skeleton Key | 119 Alliance | 27% (27%) | 3s 62c (64c, +466%) | 65 | List now |
| Roasted Boar Meat | 123 Alliance | 34% (34%) | 94c (18c, +422%) | 158 | List now |
| Target Dummy | 114 Horde | 59% (59%) | 44s 98c (8s 87c, +407%) | 69 | List now |
| Elixir of Defense | 120 Horde | 30% (30%) | 20s 13c (4s 64c, +334%) | 136 | List now |
| Redridge Goulash | 123 Alliance | - | 17s 50c (4s 14c, +323%) | 36 | List now |
| Anti-Venom | 123 Alliance | - | 2s 49c (60c, +315%) | 41 | List now |
| Major Rejuvenation Potion | 110 Alliance | 24% (24%) | 8g 48s (2g 10s, +304%) | 64 | List now |
| Elixir of Fire Power | 110 Alliance | 33% (33%) | 7s 79c (1s 98c, +293%) | 1716 | List now |
| Greater Mender's Potion | 113 Horde | 64% (64%) | 9s 99c (2s 60c, +284%) | 1886 | List now |
| Practice Lock | 111 Alliance | 39% (39%) | 3s 99c (1s 4c, +284%) | 140 | List now |
| Elixir of Minor Spirit | 119 Alliance | 36% (36%) | 8s 39c (2s 19c, +283%) | 35 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 110 Alliance | 100% (100%) | 4s 43c (10g 66s, -100%) | 216 | Hold; buy to craft |
| Heavy Leather Ammo Pouch | 110 Alliance | 100% (100%) | 10s 0c (4g 82s, -98%) | 21 | Hold; buy to craft |
| Fine Leather Tunic | 114 Horde | 100% (100%) | 8s 74c (4g 8s, -98%) | 25 | Hold; buy to craft |
| Silver Rod | 110 Alliance | 100% (100%) | 11s 20c (4g 82s, -98%) | 21 | Hold; buy to craft |
| Embossed Leather Gloves | 111 Alliance | 100% (100%) | 1s 52c (33s 85c, -96%) | 450 | Hold; buy to craft |
| Linen Boots | 111 Alliance | 100% (100%) | 2s 99c (54s 86c, -95%) | 64 | Hold; buy to craft |
| Light Leather Reagent Bag | 110 Alliance | 71% (71%) | 13s 93c (2g 30s, -94%) | 46 | Hold; buy to craft |
| Handstitched Leather Vest | 123 Alliance | 100% (100%) | 2s 92c (44s 17c, -93%) | 24 | Hold; buy to craft |
| Runed Copper Gauntlets | 111 Alliance | 100% (100%) | 2s 50c (27s 32c, -91%) | 40 | Hold; buy to craft |
| Simple Kilt | 110 Alliance | 100% (100%) | 2s 18c (23s 66c, -91%) | 98 | Hold; buy to craft |
| Embossed Leather Gloves | 114 Horde | 100% (100%) | 1s 55c (16s 23c, -90%) | 408 | Hold; buy to craft |
| Copper Chain Belt | 110 Alliance | 100% (100%) | 1s 99c (18s 22c, -89%) | 259 | Hold; buy to craft |
| Heavy Quiver | 110 Alliance | 100% (100%) | 24s 85c (2g 13s, -88%) | 52 | Hold; buy to craft |
| Heavy Linen Gloves | 111 Alliance | 100% (100%) | 1s 95c (15s 39c, -87%) | 148 | Hold; buy to craft |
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
