# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798842818). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| First Aid Kit | 117 Neutral | - (50%) | 95s 0c (8s 23c, +1054%) | 151 | List now |
| Thick Armor Kit | 116 Neutral | - (61%) | 3g 99s (38s 27c, +944%) | 33 | List now |
| Rough Sharpening Stone | 113 Horde | 45% (42%) | 69c (7c, +886%) | 781 | List now |
| Gyrochronatom | 116 Neutral | - (23%) | 80s 0c (11s 41c, +601%) | 84 | List now |
| Draught of Dream Vision | 111 Alliance | - (34%) | 49s 0c (7s 73c, +534%) | 58 | List now |
| Fire Protection Potion | 120 Horde | 71% (68%) | 84s 90c (13s 84c, +513%) | 68 | List now |
| Silver Skeleton Key | 110 Alliance | 32% (30%) | 7s 34c (1s 22c, +502%) | 344 | List now |
| Enchanted Lute | 119 Alliance | - (53%) | 13s 92c (2s 42c, +475%) | 216 | List now |
| Mystery Stew | 110 Alliance | - (23%) | 30s 0c (5s 22c, +475%) | 76 | List now |
| Coarse Blasting Powder | 119 Alliance | - (28%) | 5s 80c (1s 1c, +474%) | 432 | List now |
| Lesser Magic Wand | 114 Horde | - (100%) | 1g 25s (22s 9c, +469%) | 264 | List now |
| Rockscale Cod | 110 Alliance | 44% (42%) | 45c (8c, +462%) | 2127 | List now |
| Clever Poultice | 110 Alliance | - (24%) | 4s 52c (81c, +458%) | 433 | List now |
| Minor Arcane Elixir | 119 Alliance | 26% (25%) | 2s 93c (59c, +397%) | 298 | List now |
| Heavy Armor Kit | 113 Horde | 17% (16%) | 37s 64c (7s 86c, +379%) | 306 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 124 Horde | - (100%) | 2s 8c (12g 21s, -100%) | 73 | Hold; buy to craft |
| Golden Scale Bracers | 111 Alliance | - (100%) | 17s 0c (6g 86s, -98%) | 212 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | - (43%) | 4c (1s 54c, -97%) | 3735 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 44c (58s 48c, -96%) | 44 | Hold; buy to craft |
| Linen Reagent Bag | 110 Alliance | - (100%) | 6s 22c (1g 3s, -94%) | 60 | Hold; buy to craft |
| Brown Linen Robe | 114 Horde | - (96%) | 2s 0c (31s 43c, -94%) | 87 | Hold; buy to craft |
| Woolen Bag | 110 Alliance | - (60%) | 4s 52c (52s 94c, -91%) | 118 | Hold; buy to craft |
| Dark Leather Cloak | 110 Alliance | - (100%) | 6s 0c (68s 14c, -91%) | 94 | Hold; buy to craft |
| Strong Anti-Venom | 113 Horde | - (44%) | 2s 0c (18s 64c, -89%) | 30 | Hold; buy to craft |
| Fine Leather Pants | 110 Alliance | - (100%) | 35s 40c (2g 60s, -86%) | 26 | Hold; buy to craft |
| Embossed Leather Gloves | 113 Horde | - (100%) | 1s 74c (11s 63c, -85%) | 479 | Hold; buy to craft |
| Red Linen Bag | 110 Alliance | 10% (100%) | 3s 91c (24s 11c, -84%) | 281 | Hold; buy to craft |
| Crimson Silk Pantaloons | 113 Horde | - (100%) | 24s 85c (1g 45s, -83%) | 73 | Hold; buy to craft |
| Boiled Clams | 116 Neutral | - (30%) | 1s 0c (5s 59c, -82%) | 261 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (77%) | 5s 89c (31s 94c, -82%) | 195 | Hold; buy to craft |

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
