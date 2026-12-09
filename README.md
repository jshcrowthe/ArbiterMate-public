# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1796794404). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Linen Bandage | 117 Neutral | 70% (70%) | 15s 0c (71c, +2013%) | 152 | List now |
| Lesser Magic Wand | 113 Horde | 100% (100%) | 2g 49s (36s 49c, +585%) | 226 | List now |
| Great Rage Potion | 120 Horde | 29% (29%) | 29s 95c (4s 50c, +566%) | 257 | List now |
| Nature Protection Potion | 120 Horde | 32% (32%) | 23s 33c (3s 67c, +536%) | 143 | List now |
| First Aid Kit | 113 Horde | 23% (23%) | 7s 16c (1s 19c, +502%) | 965 | List now |
| Dark Leather Cloak | 123 Alliance | 68% (68%) | 53s 98c (9s 26c, +483%) | 39 | List now |
| Silver Skeleton Key | 111 Alliance | 58% (58%) | 3s 86c (68c, +468%) | 404 | List now |
| Silver Skeleton Key | 119 Alliance | 27% (27%) | 3s 62c (64c, +466%) | 64 | List now |
| Elixir of Giant Growth | 117 Neutral | 26% (26%) | 50s 0c (9s 37c, +434%) | 240 | List now |
| Elixir of Lesser Defense | 121 Neutral | - | 7s 24c (1s 37c, +428%) | 23 | List now |
| Gold Power Core | 124 Horde | 20% (20%) | 16s 55c (3s 15c, +425%) | 445 | List now |
| Potion of Beast Slaying | 124 Horde | 37% (37%) | 2g 0s (41s 34c, +384%) | 214 | List now |
| Draught of Detect Lesser Invisibility | 114 Horde | 93% (93%) | 14s 90c (3s 14c, +375%) | 58 | List now |
| Practice Lock | 113 Horde | 39% (39%) | 8s 0c (1s 83c, +337%) | 49 | List now |
| Dreamless Sleep Potion | 113 Horde | 39% (39%) | 13s 89c (3s 19c, +335%) | 467 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Heavy Linen Gloves | 113 Horde | 100% (100%) | 2s 99c (1g 12s, -97%) | 225 | Hold; buy to craft |
| Copper Chain Pants | 110 Alliance | 100% (100%) | 1s 75c (65s 55c, -97%) | 171 | Hold; buy to craft |
| Fine Leather Tunic | 114 Horde | 100% (100%) | 7s 8c (2g 11s, -97%) | 48 | Hold; buy to craft |
| Heavy Copper Broadsword | 111 Alliance | 100% (100%) | 12s 0c (2g 71s, -96%) | 23 | Hold; buy to craft |
| Heavy Leather Ammo Pouch | 110 Alliance | 100% (100%) | 12s 81c (2g 53s, -95%) | 40 | Hold; buy to craft |
| Embossed Leather Gloves | 111 Alliance | 100% (100%) | 1s 48c (28s 76c, -95%) | 527 | Hold; buy to craft |
| Linen Boots | 111 Alliance | 100% (100%) | 2s 67c (49s 6c, -95%) | 71 | Hold; buy to craft |
| Long Silken Cloak | 111 Alliance | 100% (100%) | 69s 99c (11g 81s, -94%) | 22 | Hold; buy to craft |
| Silver Rod | 110 Alliance | 100% (100%) | 9s 97c (1g 55s, -94%) | 67 | Hold; buy to craft |
| Runed Copper Gauntlets | 111 Alliance | 100% (100%) | 1s 90c (26s 11c, -93%) | 41 | Hold; buy to craft |
| Gem-studded Leather Belt | 113 Horde | 100% (100%) | 33s 89c (3g 81s, -91%) | 25 | Hold; buy to craft |
| Heavy Quiver | 110 Alliance | 100% (100%) | 19s 74c (2g 2s, -90%) | 54 | Hold; buy to craft |
| Handstitched Leather Vest | 123 Alliance | 100% (100%) | 4s 15c (42s 57c, -90%) | 25 | Hold; buy to craft |
| Simple Kilt | 110 Alliance | 100% (100%) | 2s 0c (19s 69c, -90%) | 118 | Hold; buy to craft |
| Rough Weightstone | 110 Alliance | 49% (49%) | 6c (43c, -86%) | 158 | Hold; buy to craft |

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
