# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798839203). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| First Aid Kit | 117 Neutral | - (53%) | 95s 0c (3s 95c, +2305%) | 150 | List now |
| Thick Armor Kit | 116 Neutral | - (61%) | 3g 99s (38s 27c, +944%) | 34 | List now |
| Longjaw Mud Snapper | 120 Horde | 34% (32%) | 87c (13c, +569%) | 947 | List now |
| Dreamweave Gloves | 114 Horde | - (98%) | 42g 56s (6g 37s, +568%) | 50 | List now |
| Draught of Dream Vision | 111 Alliance | - (34%) | 49s 0c (7s 73c, +534%) | 60 | List now |
| Fire Protection Potion | 120 Horde | 71% (68%) | 84s 90c (13s 84c, +513%) | 70 | List now |
| Lesser Magic Wand | 114 Horde | - (100%) | 1g 17s (19s 58c, +502%) | 257 | List now |
| Silver Skeleton Key | 110 Alliance | 31% (30%) | 7s 34c (1s 22c, +502%) | 357 | List now |
| Clever Poultice | 110 Alliance | - (25%) | 4s 55c (77c, +491%) | 444 | List now |
| Enchanted Lute | 119 Alliance | - (53%) | 14s 16c (2s 42c, +485%) | 224 | List now |
| Minor Arcane Elixir | 119 Alliance | 27% (26%) | 3s 19c (55c, +480%) | 302 | List now |
| Coarse Blasting Powder | 119 Alliance | - (28%) | 5s 31c (1s 1c, +426%) | 449 | List now |
| Heavy Armor Kit | 113 Horde | 16% (16%) | 37s 64c (7s 86c, +379%) | 318 | List now |
| Gold Bar | 121 Neutral | - (61%) | 1g 50s (32s 65c, +359%) | 43 | List now |
| Molten Foundry | 110 Alliance | 32% (31%) | 9g 99s (2g 18s, +358%) | 96 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 124 Horde | - (100%) | 2s 8c (12g 36s, -100%) | 75 | Hold; buy to craft |
| Golden Scale Bracers | 111 Alliance | - (100%) | 16s 83c (6g 86s, -98%) | 221 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | - (45%) | 4c (1s 55c, -97%) | 3869 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 44c (58s 48c, -96%) | 46 | Hold; buy to craft |
| Linen Reagent Bag | 110 Alliance | - (100%) | 6s 20c (1g 3s, -94%) | 62 | Hold; buy to craft |
| Brown Linen Robe | 114 Horde | - (96%) | 2s 0c (31s 43c, -94%) | 90 | Hold; buy to craft |
| Woolen Bag | 110 Alliance | - (60%) | 4s 52c (52s 94c, -91%) | 123 | Hold; buy to craft |
| Dark Leather Cloak | 110 Alliance | - (100%) | 6s 42c (68s 14c, -91%) | 98 | Hold; buy to craft |
| Embossed Leather Gloves | 113 Horde | - (100%) | 1s 64c (14s 64c, -89%) | 380 | Hold; buy to craft |
| Fine Leather Pants | 110 Alliance | - (100%) | 35s 40c (2g 60s, -86%) | 27 | Hold; buy to craft |
| Red Linen Bag | 110 Alliance | - (100%) | 3s 82c (24s 49c, -84%) | 286 | Hold; buy to craft |
| Crimson Silk Pantaloons | 113 Horde | - (100%) | 24s 85c (1g 45s, -83%) | 76 | Hold; buy to craft |
| Boiled Clams | 116 Neutral | - (30%) | 1s 0c (5s 59c, -82%) | 271 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (77%) | 5s 89c (31s 94c, -82%) | 202 | Hold; buy to craft |
| Baked Salmon | 117 Neutral | - (100%) | 10s 95c (58s 81c, -81%) | 572 | Hold; buy to craft |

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
