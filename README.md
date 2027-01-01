# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798796002). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Crimson Silk Pantaloons | 113 Horde | - | 16g 85s (1g 50s, +1021%) | 79 | List now |
| Red Linen Vest | 113 Horde | - (36%) | 22s 0c (3s 63c, +506%) | 30 | List now |
| White Linen Robe | 111 Alliance | - (65%) | 26s 0c (5s 21c, +399%) | 26 | List now |
| Fine Leather Boots | 114 Horde | - (28%) | 14s 0c (3s 26c, +329%) | 101 | List now |
| Lesser Mana Potion | 117 Neutral | - (99%) | 9s 59c (2s 35c, +308%) | 108 | List now |
| Greater Mana Potion | 123 Alliance | - (43%) | 12s 77c (3s 13c, +308%) | 496 | List now |
| Undermine Clam Chowder | 120 Horde | - | 8s 0c (1s 97c, +306%) | 35 | List now |
| Goldthorn Tea | 113 Horde | - (32%) | 4s 92c (1s 22c, +303%) | 3365 | List now |
| Filet of Redgill | 123 Alliance | - (100%) | 2s 51c (69c, +264%) | 734 | List now |
| Rainbow Fin Albacore | 111 Alliance | - (63%) | 54c (15c, +260%) | 984 | List now |
| Copper Rod | 114 Horde | - | 1s 39c (43c, +223%) | 79 | List now |
| Kaldorei Spider Kabob | 111 Alliance | - (17%) | 44c (16c, +175%) | 283 | List now |
| Elixir of Minor Force | 110 Alliance | - (40%) | 1s 76c (67c, +163%) | 2117 | List now |
| Golden Scale Bracers | 124 Horde | - | 50s 0c (19s 22c, +160%) | 23 | List now |
| Simple Dress | 114 Horde | - (100%) | 12s 36c (4s 76c, +160%) | 30 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Embossed Leather Gloves | 124 Horde | - | 3s 50c (2g 42s, -99%) | 123 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | - (73%) | 5c (2s 6c, -98%) | 3123 | Hold; buy to craft |
| Golden Scale Bracers | 111 Alliance | - (100%) | 17s 54c (7g 12s, -98%) | 230 | Hold; buy to craft |
| Linen Reagent Bag | 110 Alliance | - | 6s 30c (2g 47s, -97%) | 27 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 30c (74s 31c, -97%) | 39 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (100%) | 1s 81c (52s 41c, -97%) | 128 | Hold; buy to craft |
| Brown Linen Robe | 114 Horde | - (100%) | 1s 64c (35s 50c, -95%) | 86 | Hold; buy to craft |
| Woolen Bag | 110 Alliance | - (95%) | 3s 83c (76s 6c, -95%) | 90 | Hold; buy to craft |
| Embossed Leather Gloves | 113 Horde | - (100%) | 1s 97c (34s 22c, -94%) | 164 | Hold; buy to craft |
| Quickdraw Quiver | 110 Alliance | - (100%) | 22s 79c (2g 93s, -92%) | 24 | Hold; buy to craft |
| Red Linen Bag | 110 Alliance | - (100%) | 3s 59c (38s 94c, -91%) | 183 | Hold; buy to craft |
| Silvered Bronze Gauntlets | 110 Alliance | - | 15s 14c (1g 25s, -88%) | 59 | Hold; buy to craft |
| Fine Leather Pants | 110 Alliance | - (100%) | 36s 3c (2g 96s, -88%) | 25 | Hold; buy to craft |
| Baked Salmon | 117 Neutral | - (100%) | 17s 41c (1g 17s, -85%) | 275 | Hold; buy to craft |
| Strong Anti-Venom | 113 Horde | - (55%) | 4s 0c (21s 44c, -81%) | 29 | Hold; buy to craft |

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
