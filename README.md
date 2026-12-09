# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1796801605). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Discolored Healing Potion | 114 Horde | 48% (44%) | 8s 73c (56c, +1459%) | 170 | List now |
| First Aid Kit | 117 Neutral | 63% (60%) | 37s 72c (3s 84c, +882%) | 73 | List now |
| Linen Bandage | 117 Neutral | 66% (66%) | 14s 33c (1s 52c, +843%) | 150 | List now |
| Rockscale Cod | 124 Horde | 47% (41%) | 1s 49c (21c, +610%) | 1535 | List now |
| Great Rage Potion | 120 Horde | 31% (29%) | 29s 95c (4s 50c, +566%) | 237 | List now |
| Dark Leather Cloak | 123 Alliance | 68% (68%) | 53s 98c (9s 26c, +483%) | 36 | List now |
| Nature Protection Potion | 120 Horde | 32% (30%) | 22s 68c (3s 92c, +479%) | 134 | List now |
| Elixir of Lesser Defense | 116 Neutral | 30% (30%) | 44s 0c (7s 68c, +473%) | 41 | List now |
| Practice Lock | 110 Alliance | 38% (35%) | 4s 40c (79c, +457%) | 131 | List now |
| Elixir of Giant Growth | 117 Neutral | 28% (26%) | 50s 0c (9s 37c, +434%) | 222 | List now |
| Silver Skeleton Key | 111 Alliance | 60% (56%) | 3s 65c (69c, +429%) | 374 | List now |
| Elixir of Lesser Defense | 121 Neutral | - | 7s 24c (1s 37c, +428%) | 21 | List now |
| Gold Power Core | 124 Horde | 21% (20%) | 18s 43c (3s 68c, +401%) | 426 | List now |
| Lodestone | 119 Alliance | 39% (36%) | 8s 28c (1s 70c, +387%) | 146 | List now |
| Greater Mender's Potion | 123 Alliance | 67% (58%) | 7s 11c (1s 50c, +374%) | 173 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 110 Alliance | 100% (100%) | 1s 97c (10g 23s, -100%) | 205 | Hold; buy to craft |
| Practice Lock | 117 Neutral | 61% (61%) | 1s 0c (57s 90c, -98%) | 20 | Hold; buy to craft |
| Flying Tiger Goggles | 110 Alliance | - | 5s 30c (2g 96s, -98%) | 109 | Hold; buy to craft |
| Heavy Linen Gloves | 113 Horde | 100% (100%) | 2s 99c (1g 8s, -97%) | 216 | Hold; buy to craft |
| Rough Copper Vest | 111 Alliance | 100% (100%) | 1s 68c (57s 22c, -97%) | 41 | Hold; buy to craft |
| Fine Leather Tunic | 114 Horde | 100% (100%) | 7s 8c (2g 11s, -97%) | 45 | Hold; buy to craft |
| Copper Chain Pants | 110 Alliance | 100% (100%) | 1s 96c (50s 0c, -96%) | 209 | Hold; buy to craft |
| Heavy Copper Broadsword | 111 Alliance | 100% (100%) | 12s 0c (2g 71s, -96%) | 21 | Hold; buy to craft |
| Lesser Magic Wand | 113 Horde | 100% (100%) | 1s 63c (34s 8c, -95%) | 224 | Hold; buy to craft |
| Embossed Leather Gloves | 111 Alliance | 100% (100%) | 1s 48c (28s 76c, -95%) | 487 | Hold; buy to craft |
| Heavy Leather Ammo Pouch | 110 Alliance | 20% (100%) | 13s 23c (2g 53s, -95%) | 37 | Hold; buy to craft |
| Long Silken Cloak | 111 Alliance | 47% (100%) | 62s 49c (10g 85s, -94%) | 22 | Hold; buy to craft |
| Linen Boots | 111 Alliance | 100% (100%) | 2s 67c (42s 91c, -94%) | 76 | Hold; buy to craft |
| Runed Copper Gauntlets | 111 Alliance | 100% (100%) | 1s 71c (19s 37c, -91%) | 53 | Hold; buy to craft |
| Handstitched Leather Vest | 123 Alliance | 100% (100%) | 3s 71c (39s 68c, -91%) | 25 | Hold; buy to craft |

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
