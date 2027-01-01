# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798774402). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Anti-Venom | 113 Horde | - | 4s 30c (31c, +1287%) | 606 | List now |
| Crimson Silk Pantaloons | 113 Horde | - | 20g 17s (1g 52s, +1227%) | 78 | List now |
| Embossed Leather Gloves | 124 Horde | - | 8g 74s (2g 44s, +257%) | 122 | List now |
| Rough Bronze Shoulders | 113 Horde | - | 60s 99c (19s 21c, +217%) | 24 | List now |
| Golden Scale Bracers | 124 Horde | - | 50s 0c (19s 22c, +160%) | 23 | List now |
| Copper Tube | 117 Neutral | - | 5s 0c (2s 12c, +136%) | 24 | List now |
| Elixir of Greater Agility | 119 Alliance | - | 42s 0c (17s 98c, +134%) | 26 | List now |
| Greater Mender's Potion | 123 Alliance | - | 4s 99c (2s 14c, +133%) | 219 | List now |
| Silver Contact | 113 Horde | - | 94c (44c, +114%) | 535 | List now |
| Big Iron Bomb | 123 Alliance | - | 47s 49c (23s 36c, +103%) | 66 | List now |
| Magenta Dye | 119 Alliance | - | 52s 90c (26s 53c, +99%) | 30 | List now |
| Transmute: Elemental Fire | 120 Horde | - | 31s 74c (16s 46c, +93%) | 165 | List now |
| Mote of Magic | 123 Alliance | - | 10s 61c (5s 56c, +91%) | 162 | List now |
| Red Firework | 113 Horde | - | 14s 49c (7s 89c, +84%) | 80 | List now |
| Embossed Leather Gloves | 113 Horde | - | 77s 53c (42s 34c, +83%) | 131 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 110 Alliance | - | 1s 44c (1g 7s, -99%) | 61 | Hold; buy to craft |
| Woolen Bag | 110 Alliance | - | 3s 50c (2g 44s, -99%) | 27 | Hold; buy to craft |
| Quickdraw Quiver | 110 Alliance | - | 22s 80c (3g 5s, -93%) | 23 | Hold; buy to craft |
| Red Linen Bag | 110 Alliance | - (100%) | 3s 37c (44s 54c, -92%) | 158 | Hold; buy to craft |
| Dark Leather Cloak | 110 Alliance | - | 6s 89c (76s 2c, -91%) | 94 | Hold; buy to craft |
| Silver Rod | 110 Alliance | - | 14s 0c (1g 17s, -88%) | 61 | Hold; buy to craft |
| Baked Salmon | 117 Neutral | - (100%) | 17s 42c (1g 37s, -87%) | 228 | Hold; buy to craft |
| Small Silk Pack | 110 Alliance | - | 21s 72c (1g 69s, -87%) | 44 | Hold; buy to craft |
| Green Silk Pack | 110 Alliance | - | 61s 66c (2g 57s, -76%) | 33 | Hold; buy to craft |
| Azure Silk Hood | 110 Alliance | - | 16s 92c (66s 89c, -75%) | 130 | Hold; buy to craft |
| Gem-studded Leather Belt | 110 Alliance | - (86%) | 41s 47c (1g 32s, -69%) | 23 | Hold; buy to craft |
| Hillman's Shoulders | 110 Alliance | - | 17s 0c (51s 92c, -67%) | 186 | Hold; buy to craft |
| Spotted Yellowtail | 117 Neutral | - (29%) | 1s 18c (2s 70c, -56%) | 70 | Hold; buy to craft |
| Dry Pork Ribs | 117 Neutral | - | 1s 0c (2s 23c, -55%) | 52 | Hold; buy to craft |
| Black Mageweave Gloves | 110 Alliance | - (55%) | 44s 68c (88s 72c, -50%) | 146 | Hold; buy to craft |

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
