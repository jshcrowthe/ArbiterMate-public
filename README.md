# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798792400). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Anti-Venom | 113 Horde | - | 4s 30c (31c, +1287%) | 606 | List now |
| Crimson Silk Pantaloons | 113 Horde | - | 20g 17s (1g 52s, +1227%) | 78 | List now |
| White Linen Robe | 111 Alliance | - (65%) | 26s 0c (5s 21c, +399%) | 26 | List now |
| Greater Mana Potion | 123 Alliance | - (46%) | 13s 90c (3s 11c, +347%) | 493 | List now |
| Incense Candle | 124 Horde | - | 8s 0c (1s 86c, +330%) | 92 | List now |
| Lesser Mana Potion | 117 Neutral | - (99%) | 9s 59c (2s 35c, +308%) | 108 | List now |
| Undermine Clam Chowder | 120 Horde | - | 8s 0c (1s 97c, +306%) | 35 | List now |
| Simple Dress | 114 Horde | - (100%) | 13s 75c (3s 46c, +297%) | 25 | List now |
| Rainbow Fin Albacore | 111 Alliance | - (63%) | 57c (15c, +280%) | 984 | List now |
| Filet of Redgill | 123 Alliance | - (100%) | 2s 51c (69c, +264%) | 734 | List now |
| Copper Rod | 114 Horde | - | 1s 39c (43c, +223%) | 79 | List now |
| Simple Poultice | 110 Alliance | - (35%) | 1s 0c (31c, +223%) | 559 | List now |
| Kaldorei Spider Kabob | 111 Alliance | - (19%) | 44c (14c, +214%) | 267 | List now |
| Hi-Explosive Bomb | 123 Alliance | - (36%) | 35s 0c (12s 91c, +171%) | 359 | List now |
| Elixir of Minor Force | 110 Alliance | - (40%) | 1s 80c (67c, +169%) | 2117 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Rough Weightstone | 114 Horde | - (73%) | 5c (2s 6c, -98%) | 3123 | Hold; buy to craft |
| Linen Reagent Bag | 110 Alliance | - | 6s 30c (2g 47s, -97%) | 27 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (100%) | 1s 71c (65s 26c, -97%) | 102 | Hold; buy to craft |
| Woolen Bag | 110 Alliance | - (100%) | 3s 75c (80s 25c, -95%) | 85 | Hold; buy to craft |
| Embossed Leather Gloves | 113 Horde | - (100%) | 2s 7c (36s 78c, -94%) | 152 | Hold; buy to craft |
| Silvered Bronze Gauntlets | 110 Alliance | - | 13s 99c (1g 81s, -92%) | 39 | Hold; buy to craft |
| Quickdraw Quiver | 110 Alliance | - (100%) | 22s 79c (2g 93s, -92%) | 24 | Hold; buy to craft |
| Red Linen Bag | 110 Alliance | - (100%) | 3s 55c (38s 94c, -91%) | 183 | Hold; buy to craft |
| Fine Leather Pants | 110 Alliance | - (100%) | 36s 3c (2g 96s, -88%) | 25 | Hold; buy to craft |
| Baked Salmon | 117 Neutral | - (100%) | 17s 41c (1g 17s, -85%) | 275 | Hold; buy to craft |
| Strong Anti-Venom | 113 Horde | - | 4s 0c (24s 24c, -83%) | 25 | Hold; buy to craft |
| Silver Rod | 110 Alliance | - (100%) | 15s 0c (83s 59c, -82%) | 91 | Hold; buy to craft |
| Small Silk Pack | 110 Alliance | - (88%) | 21s 55c (82s 23c, -74%) | 107 | Hold; buy to craft |
| Filet of Redgill | 114 Horde | - | 16c (59c, -73%) | 81 | Hold; buy to craft |
| Rough Weightstone | 113 Horde | - (48%) | 9c (31c, -71%) | 112 | Hold; buy to craft |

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
