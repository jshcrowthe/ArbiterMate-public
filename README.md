# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798778007). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Anti-Venom | 113 Horde | - | 4s 30c (31c, +1287%) | 606 | List now |
| Crimson Silk Pantaloons | 113 Horde | - | 20g 17s (1g 52s, +1227%) | 78 | List now |
| Filet of Redgill | 123 Alliance | - (100%) | 6s 65c (56c, +1088%) | 684 | List now |
| Green Firework | 120 Horde | - | 50s 0c (7s 26c, +589%) | 22 | List now |
| Lesser Invisibility Potion | 114 Horde | - (74%) | 9s 48c (2s 8c, +356%) | 346 | List now |
| Rough Bronze Shoulders | 113 Horde | - | 60s 99c (19s 21c, +217%) | 24 | List now |
| Golden Scale Bracers | 124 Horde | - | 50s 0c (19s 22c, +160%) | 23 | List now |
| Lesser Stoneshield Potion | 114 Horde | - | 11s 54c (4s 62c, +150%) | 30 | List now |
| Copper Tube | 117 Neutral | - | 5s 0c (2s 12c, +136%) | 24 | List now |
| Elixir of Greater Agility | 119 Alliance | - | 42s 0c (17s 98c, +134%) | 26 | List now |
| Greater Mender's Potion | 123 Alliance | - | 4s 99c (2s 14c, +133%) | 219 | List now |
| White Linen Robe | 111 Alliance | - (65%) | 11s 66c (5s 21c, +124%) | 26 | List now |
| Golden Scale Bracers | 111 Alliance | - | 23g 2s (10g 55s, +118%) | 154 | List now |
| Big Iron Bomb | 123 Alliance | - | 47s 49c (23s 36c, +103%) | 66 | List now |
| Magenta Dye | 119 Alliance | - (34%) | 52s 55c (27s 28c, +93%) | 31 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 110 Alliance | - | 1s 44c (1g 7s, -99%) | 61 | Hold; buy to craft |
| Woolen Bag | 110 Alliance | - | 3s 50c (2g 44s, -99%) | 27 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | - | 8c (2s 16c, -96%) | 2985 | Hold; buy to craft |
| Quickdraw Quiver | 110 Alliance | - | 22s 80c (3g 5s, -93%) | 23 | Hold; buy to craft |
| Red Linen Bag | 110 Alliance | - (100%) | 3s 35c (41s 62c, -92%) | 170 | Hold; buy to craft |
| Dark Leather Cloak | 110 Alliance | - | 6s 89c (76s 2c, -91%) | 94 | Hold; buy to craft |
| Silver Rod | 110 Alliance | - | 14s 0c (1g 17s, -88%) | 61 | Hold; buy to craft |
| Baked Salmon | 117 Neutral | - (100%) | 17s 42c (1g 37s, -87%) | 228 | Hold; buy to craft |
| Small Silk Pack | 110 Alliance | - | 21s 51c (1g 33s, -84%) | 58 | Hold; buy to craft |
| Azure Silk Hood | 110 Alliance | - | 16s 92c (66s 89c, -75%) | 130 | Hold; buy to craft |
| Hillman's Shoulders | 110 Alliance | - | 17s 0c (51s 92c, -67%) | 186 | Hold; buy to craft |
| Green Silk Pack | 110 Alliance | - | 62s 56c (1g 79s, -65%) | 55 | Hold; buy to craft |
| Gem-studded Leather Belt | 110 Alliance | - (77%) | 42s 60c (1g 9s, -61%) | 31 | Hold; buy to craft |
| Dry Pork Ribs | 117 Neutral | - | 1s 0c (2s 23c, -55%) | 52 | Hold; buy to craft |
| Mote of Magic | 119 Alliance | - (29%) | 2c (4c, -50%) | 112 | Hold; buy to craft |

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
