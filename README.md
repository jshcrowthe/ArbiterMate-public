# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1796736804). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Transmute: Water to Undeath | 124 Horde | - | 1g 79s (33s 6c, +441%) | 299 | List now |
| Gyrochronatom | 124 Horde | 100% (100%) | 44s 21c (21s 62c, +104%) | 69 | List now |
| Embossed Leather Gloves | 114 Horde | 100% (100%) | 48s 76c (25s 31c, +93%) | 252 | List now |
| Hi-Explosive Bomb | 119 Alliance | 62% (62%) | 35s 0c (20s 91c, +67%) | 80 | List now |
| Spotted Yellowtail | 114 Horde | 23% (23%) | 81c (50c, +62%) | 3780 | List now |
| Small Silk Pack | 113 Horde | - | 1g 46s (93s 70c, +56%) | 81 | List now |
| Ez-Thro Dynamite | 111 Alliance | 24% (24%) | 6s 41c (4s 41c, +45%) | 231 | List now |
| Fermenter | 119 Alliance | - | 17s 49c (12s 13c, +44%) | 21 | List now |
| Lesser Mana Oil | 120 Horde | 29% (29%) | 19s 16c (13s 43c, +43%) | 32 | List now |
| Runed Copper Gauntlets | 111 Alliance | 100% (100%) | 73s 98c (52s 32c, +41%) | 20 | List now |
| The Big One | 114 Horde | 39% (39%) | 50s 31c (37s 25c, +35%) | 38 | List now |
| Toughened Leather Gloves | 110 Alliance | - | 86s 0c (63s 88c, +35%) | 38 | List now |
| Lesser Mana Oil | 116 Neutral | - | 42s 50c (32s 55c, +31%) | 26 | List now |
| Light Leather | 121 Neutral | 16% (16%) | 79c (61c, +30%) | 182 | List now |
| Heavy Weightstone | 110 Alliance | 24% (24%) | 5s 11c (3s 96c, +29%) | 162 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Heavy Quiver | 110 Alliance | 100% (100%) | 20s 90c (3g 12s, -93%) | 34 | Hold; buy to craft |
| Truesilver Rod | 110 Alliance | - | 39s 98c (2g 35s, -83%) | 49 | Hold; buy to craft |
| Lean Wolf Steak | 111 Alliance | - | 2s 0c (3s 6c, -35%) | 27 | Hold; buy to craft |
| Runecloth Reagent Bag | 110 Alliance | - | 2g 70s (3g 82s, -29%) | 87 | Hold; buy to craft |
| Filet of Redgill | 110 Alliance | 11% (11%) | 15c (20c, -25%) | 526 | Hold; buy to craft |
| Azure Gustwoven Bracers | 113 Horde | - | 37s 79c (50s 4c, -24%) | 21 | Hold; buy to craft |
| Raging Raptor Ribs | 114 Horde | 20% (20%) | 4s 94c (6s 50c, -24%) | 133 | Hold; buy to craft |
| Goblin Rocket Fuel | 119 Alliance | - | 19s 49c (25s 21c, -23%) | 141 | Hold; buy to craft |
| Tin Bar | 120 Horde | - | 2s 26c (2s 92c, -23%) | 276 | Hold; buy to craft |
| Wild Leather Cloak | 111 Alliance | - | 97s 50c (1g 25s, -22%) | 26 | Hold; buy to craft |
| Azure Silk Hood | 110 Alliance | 22% (22%) | 14s 55c (18s 66c, -22%) | 207 | Hold; buy to craft |
| Great Rage Potion | 117 Neutral | 40% (40%) | 4s 37c (5s 57c, -22%) | 92 | Hold; buy to craft |
| Fermenter | 110 Alliance | 12% (12%) | 46s 54c (56s 42c, -18%) | 25 | Hold; buy to craft |
| Spiced Wolf Meat | 119 Alliance | 11% (11%) | 36c (43c, -16%) | 95 | Hold; buy to craft |
| Rockscale Cod | 119 Alliance | - | 40c (47c, -15%) | 101 | Hold; buy to craft |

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
