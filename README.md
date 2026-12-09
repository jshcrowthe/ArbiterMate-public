# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1796790806). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Linen Bandage | 117 Neutral | 70% (70%) | 12s 58c (71c, +1672%) | 154 | List now |
| Lesser Magic Wand | 113 Horde | 100% (100%) | 4g 19s (38s 59c, +988%) | 216 | List now |
| Nature Protection Potion | 120 Horde | 32% (32%) | 23s 33c (3s 67c, +536%) | 145 | List now |
| Dark Leather Cloak | 123 Alliance | 68% (68%) | 53s 98c (9s 26c, +483%) | 40 | List now |
| Silver Skeleton Key | 119 Alliance | 27% (27%) | 3s 62c (64c, +466%) | 65 | List now |
| Swim Speed Potion | 114 Horde | 61% (61%) | 4s 17c (77c, +442%) | 552 | List now |
| Dreamless Sleep Potion | 113 Horde | 40% (40%) | 17s 9c (3s 17c, +439%) | 472 | List now |
| Rough Blasting Powder | 113 Horde | 39% (39%) | 75c (14c, +436%) | 5554 | List now |
| Elixir of Giant Growth | 117 Neutral | 26% (26%) | 50s 0c (9s 37c, +434%) | 243 | List now |
| Elixir of Lesser Defense | 121 Neutral | - | 7s 24c (1s 37c, +428%) | 23 | List now |
| Target Dummy | 114 Horde | 59% (59%) | 44s 98c (8s 87c, +407%) | 69 | List now |
| Potion of Beast Slaying | 124 Horde | 37% (37%) | 2g 0s (41s 34c, +384%) | 217 | List now |
| Draught of Detect Lesser Invisibility | 114 Horde | 93% (93%) | 14s 90c (3s 14c, +375%) | 59 | List now |
| Practice Lock | 113 Horde | 39% (39%) | 8s 0c (1s 83c, +337%) | 50 | List now |
| Gold Bar | 116 Neutral | 41% (41%) | 70s 0c (16s 24c, +331%) | 520 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Rough Copper Vest | 111 Alliance | 100% (100%) | 1s 67c (65s 77c, -97%) | 39 | Hold; buy to craft |
| Heavy Linen Gloves | 113 Horde | 100% (100%) | 2s 99c (1g 15s, -97%) | 221 | Hold; buy to craft |
| Copper Chain Pants | 110 Alliance | 100% (100%) | 1s 97c (65s 55c, -97%) | 173 | Hold; buy to craft |
| Fine Leather Tunic | 114 Horde | 100% (100%) | 7s 8c (2g 11s, -97%) | 49 | Hold; buy to craft |
| Heavy Leather Ammo Pouch | 110 Alliance | 100% (100%) | 10s 13c (2g 93s, -97%) | 35 | Hold; buy to craft |
| Linen Boots | 111 Alliance | 100% (100%) | 2s 68c (52s 52c, -95%) | 67 | Hold; buy to craft |
| Embossed Leather Gloves | 111 Alliance | 100% (100%) | 1s 50c (28s 76c, -95%) | 534 | Hold; buy to craft |
| Long Silken Cloak | 111 Alliance | 100% (100%) | 74s 99c (12g 36s, -94%) | 21 | Hold; buy to craft |
| Silver Rod | 110 Alliance | 100% (100%) | 9s 97c (1g 55s, -94%) | 68 | Hold; buy to craft |
| Handstitched Leather Vest | 123 Alliance | 100% (100%) | 3s 28c (42s 57c, -92%) | 25 | Hold; buy to craft |
| Gem-studded Leather Belt | 113 Horde | 100% (100%) | 33s 89c (3g 81s, -91%) | 25 | Hold; buy to craft |
| Simple Kilt | 110 Alliance | 100% (100%) | 2s 0c (20s 79c, -90%) | 113 | Hold; buy to craft |
| Heavy Quiver | 110 Alliance | 100% (100%) | 19s 74c (2g 2s, -90%) | 55 | Hold; buy to craft |
| Brown Linen Robe | 111 Alliance | 100% (100%) | 2s 59c (16s 93c, -85%) | 71 | Hold; buy to craft |
| Heavy Linen Gloves | 111 Alliance | 100% (100%) | 1s 96c (12s 31c, -84%) | 192 | Hold; buy to craft |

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
