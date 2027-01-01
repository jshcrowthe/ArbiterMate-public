# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798785199). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Anti-Venom | 113 Horde | - | 4s 30c (31c, +1287%) | 606 | List now |
| Crimson Silk Pantaloons | 113 Horde | - | 20g 17s (1g 52s, +1227%) | 78 | List now |
| Handstitched Linen Britches | 114 Horde | - | 14g 2s (1g 10s, +1171%) | 26 | List now |
| Golden Scale Bracers | 111 Alliance | - | 123g 19s (10g 55s, +1067%) | 154 | List now |
| Filet of Redgill | 123 Alliance | - (100%) | 4s 7c (69c, +490%) | 734 | List now |
| White Linen Robe | 111 Alliance | - (65%) | 26s 0c (5s 21c, +399%) | 26 | List now |
| Rainbow Fin Albacore | 111 Alliance | - (70%) | 65c (14c, +364%) | 968 | List now |
| Undermine Clam Chowder | 120 Horde | - | 8s 0c (1s 97c, +306%) | 35 | List now |
| Red Firework | 114 Horde | - (100%) | 16s 54c (4s 8c, +305%) | 160 | List now |
| Lesser Mana Potion | 117 Neutral | - (99%) | 9s 21c (2s 35c, +292%) | 108 | List now |
| Silver Skeleton Key | 117 Neutral | - (100%) | 8s 0c (2s 9c, +283%) | 36 | List now |
| Simple Poultice | 110 Alliance | - (35%) | 1s 0c (31c, +223%) | 559 | List now |
| Lesser Invisibility Potion | 114 Horde | - (63%) | 6s 91c (2s 17c, +218%) | 354 | List now |
| Savory Deviate Delight | 123 Alliance | - (66%) | 10s 55c (3s 75c, +181%) | 761 | List now |
| Simple Dress | 114 Horde | - (100%) | 9s 66c (3s 46c, +179%) | 25 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Rough Weightstone | 114 Horde | - (84%) | 5c (2s 7c, -98%) | 3116 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (100%) | 1s 65c (65s 89c, -97%) | 101 | Hold; buy to craft |
| Woolen Bag | 110 Alliance | - (100%) | 3s 75c (80s 25c, -95%) | 85 | Hold; buy to craft |
| Embossed Leather Gloves | 113 Horde | - (100%) | 2s 7c (36s 78c, -94%) | 152 | Hold; buy to craft |
| Quickdraw Quiver | 110 Alliance | - (100%) | 22s 79c (2g 93s, -92%) | 24 | Hold; buy to craft |
| Red Linen Bag | 110 Alliance | - (100%) | 3s 41c (41s 62c, -92%) | 170 | Hold; buy to craft |
| Fine Leather Pants | 110 Alliance | - (100%) | 37s 17c (3g 18s, -88%) | 23 | Hold; buy to craft |
| Silver Rod | 110 Alliance | - | 14s 0c (1g 17s, -88%) | 61 | Hold; buy to craft |
| Baked Salmon | 117 Neutral | - (100%) | 17s 41c (1g 17s, -85%) | 275 | Hold; buy to craft |
| Small Silk Pack | 110 Alliance | - (100%) | 21s 52c (92s 10c, -77%) | 92 | Hold; buy to craft |
| Azure Silk Hood | 110 Alliance | - | 17s 2c (66s 89c, -75%) | 130 | Hold; buy to craft |
| Filet of Redgill | 114 Horde | - | 16c (59c, -73%) | 81 | Hold; buy to craft |
| Mote of Magic | 119 Alliance | - (25%) | 1c (3c, -67%) | 123 | Hold; buy to craft |
| Hillman's Shoulders | 110 Alliance | - | 15s 90c (46s 77c, -66%) | 217 | Hold; buy to craft |
| Bolt of Runecloth | 125 Neutral | - | 32s 0c (87s 34c, -63%) | 23 | Hold; buy to craft |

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
