# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1796798010). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Linen Bandage | 117 Neutral | 70% (70%) | 15s 0c (71c, +2013%) | 146 | List now |
| Lesser Discolored Healing Potion | 114 Horde | 48% (44%) | 8s 73c (56c, +1459%) | 176 | List now |
| Green Woolen Bag | 113 Horde | 57% (57%) | 24g 97s (1g 98s, +1158%) | 53 | List now |
| Practice Lock | 110 Alliance | 41% (38%) | 4s 40c (44c, +900%) | 124 | List now |
| Great Rage Potion | 120 Horde | 30% (29%) | 29s 95c (4s 50c, +566%) | 247 | List now |
| Hi-Impact Mithril Slugs | 116 Neutral | 65% (65%) | 25c (4c, +525%) | 27981 | List now |
| Dark Leather Cloak | 123 Alliance | 68% (68%) | 53s 98c (9s 26c, +483%) | 38 | List now |
| Nature Protection Potion | 120 Horde | 32% (30%) | 22s 68c (3s 92c, +479%) | 139 | List now |
| Elixir of Lesser Defense | 116 Neutral | 30% (30%) | 44s 0c (7s 68c, +473%) | 43 | List now |
| Silver Skeleton Key | 119 Alliance | 29% (27%) | 3s 62c (64c, +466%) | 62 | List now |
| Silver Skeleton Key | 111 Alliance | 60% (58%) | 3s 69c (68c, +443%) | 388 | List now |
| Elixir of Giant Growth | 117 Neutral | 26% (26%) | 50s 0c (9s 37c, +434%) | 230 | List now |
| Elixir of Lesser Defense | 121 Neutral | - | 7s 24c (1s 37c, +428%) | 22 | List now |
| Gold Power Core | 124 Horde | 20% (20%) | 18s 43c (3s 68c, +401%) | 443 | List now |
| Nightscape Headband | 110 Alliance | 100% (100%) | 3g 95s (79s 93c, +395%) | 748 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Flying Tiger Goggles | 110 Alliance | - | 5s 30c (2g 96s, -98%) | 114 | Hold; buy to craft |
| Heavy Linen Gloves | 113 Horde | 100% (100%) | 2s 99c (1g 8s, -97%) | 225 | Hold; buy to craft |
| Rough Copper Vest | 111 Alliance | 100% (100%) | 1s 68c (57s 22c, -97%) | 43 | Hold; buy to craft |
| Fine Leather Tunic | 114 Horde | 100% (100%) | 7s 8c (2g 11s, -97%) | 46 | Hold; buy to craft |
| Copper Chain Pants | 110 Alliance | 100% (100%) | 1s 95c (52s 43c, -96%) | 207 | Hold; buy to craft |
| Heavy Copper Broadsword | 111 Alliance | 100% (100%) | 12s 0c (2g 71s, -96%) | 22 | Hold; buy to craft |
| Lesser Magic Wand | 113 Horde | 100% (100%) | 1s 63c (34s 8c, -95%) | 233 | Hold; buy to craft |
| Embossed Leather Gloves | 111 Alliance | 100% (100%) | 1s 48c (28s 76c, -95%) | 506 | Hold; buy to craft |
| Heavy Leather Ammo Pouch | 110 Alliance | 19% (100%) | 13s 23c (2g 53s, -95%) | 39 | Hold; buy to craft |
| Long Silken Cloak | 111 Alliance | 100% (100%) | 62s 49c (10g 85s, -94%) | 23 | Hold; buy to craft |
| Linen Boots | 111 Alliance | 100% (100%) | 2s 67c (42s 91c, -94%) | 79 | Hold; buy to craft |
| Runed Copper Gauntlets | 111 Alliance | 100% (100%) | 1s 90c (26s 11c, -93%) | 40 | Hold; buy to craft |
| Gem-studded Leather Belt | 113 Horde | 100% (100%) | 33s 89c (3g 81s, -91%) | 24 | Hold; buy to craft |
| Heavy Quiver | 110 Alliance | 6% (100%) | 19s 74c (2g 2s, -90%) | 52 | Hold; buy to craft |
| Handstitched Leather Vest | 123 Alliance | 100% (100%) | 4s 15c (42s 57c, -90%) | 24 | Hold; buy to craft |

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
