# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1796758403). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Slitherskin Mackerel | 113 Horde | 97% (97%) | 9s 86c (89c, +1008%) | 577 | List now |
| Goretusk Liver Pie | 110 Alliance | 38% (38%) | 7s 81c (99c, +689%) | 177 | List now |
| Greater Mender's Potion | 120 Horde | 50% (50%) | 9s 0c (1s 34c, +572%) | 113 | List now |
| Silver Contact | 110 Alliance | 30% (30%) | 1s 29c (29c, +345%) | 1508 | List now |
| Swim Speed Potion | 113 Horde | 30% (30%) | 24s 44c (5s 79c, +322%) | 380 | List now |
| Large Seaforium Charge | 111 Alliance | 27% (27%) | 45s 43c (12s 25c, +271%) | 327 | List now |
| Minor Troll's Blood Elixir | 111 Alliance | 48% (48%) | 2s 48c (67c, +270%) | 204 | List now |
| Incense Candle | 114 Horde | 47% (47%) | 3s 29c (89c, +270%) | 219 | List now |
| Gyrochronatom | 124 Horde | 95% (95%) | 80s 0c (22s 46c, +256%) | 70 | List now |
| Simple Poultice | 111 Alliance | 45% (45%) | 1s 0c (29c, +245%) | 1100 | List now |
| Minor Arcane Elixir | 120 Horde | - | 3s 0c (88c, +241%) | 44 | List now |
| Transmute: Water to Undeath | 124 Horde | - | 1g 27s (37s 86c, +237%) | 315 | List now |
| Mystic Heavy Armor Kit | 116 Neutral | - | 72s 0c (21s 38c, +237%) | 22 | List now |
| Potion of Beast Slaying | 123 Alliance | 100% (100%) | 89s 99c (27s 28c, +230%) | 83 | List now |
| Succulent Pork Ribs | 110 Alliance | 30% (30%) | 6s 82c (2s 13c, +220%) | 181 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Fine Leather Tunic | 114 Horde | 100% (100%) | 8s 74c (4g 8s, -98%) | 25 | Hold; buy to craft |
| Embossed Leather Gloves | 111 Alliance | 100% (100%) | 1s 60c (53s 66c, -97%) | 279 | Hold; buy to craft |
| Light Leather Reagent Bag | 110 Alliance | - | 16s 99c (4g 65s, -96%) | 22 | Hold; buy to craft |
| Linen Boots | 111 Alliance | 100% (100%) | 2s 98c (62s 27c, -95%) | 56 | Hold; buy to craft |
| Runed Copper Gauntlets | 111 Alliance | 100% (100%) | 2s 15c (35s 60c, -94%) | 30 | Hold; buy to craft |
| Dragonbreath Chili | 116 Neutral | - | 4s 99c (59s 84c, -92%) | 67 | Hold; buy to craft |
| Embossed Leather Gloves | 114 Horde | 100% (100%) | 1s 57c (16s 23c, -90%) | 408 | Hold; buy to craft |
| Copper Chain Belt | 110 Alliance | 100% (100%) | 2s 5c (20s 84c, -90%) | 223 | Hold; buy to craft |
| Heavy Quiver | 110 Alliance | 100% (100%) | 25s 15c (2g 42s, -90%) | 45 | Hold; buy to craft |
| Brown Linen Robe | 111 Alliance | 100% (100%) | 2s 0c (18s 76c, -89%) | 63 | Hold; buy to craft |
| Heavy Linen Gloves | 111 Alliance | 100% (100%) | 1s 85c (16s 90c, -89%) | 133 | Hold; buy to craft |
| Lean Wolf Steak | 110 Alliance | 44% (44%) | 3s 30c (16s 85c, -80%) | 90 | Hold; buy to craft |
| Truesilver Rod | 110 Alliance | 39% (39%) | 39s 8c (1g 82s, -79%) | 67 | Hold; buy to craft |
| Small Silk Pack | 113 Horde | 100% (100%) | 20s 91c (69s 64c, -70%) | 121 | Hold; buy to craft |
| Spiced Wolf Meat | 117 Neutral | 32% (32%) | 1s 0c (3s 15c, -68%) | 65 | Hold; buy to craft |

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
