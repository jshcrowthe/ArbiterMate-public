# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1796805206). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Handstitched Leather Belt | 123 Alliance | 36% (28%) | 3s 75c (3s 0c, +25%) | 23 | List now |
| Woolen Bag | 113 Horde | 32% (24%) | 3s 47c (3s 23c, +7%) | 69 | List now |
| Silver Rod | 114 Horde | 24% (18%) | 10s 15c (8s 31c, +22%) | 232 | List now |
| Superior Mender's Potion | 111 Alliance | 17% (12%) | 99s 85c (90s 1c, +11%) | 83 | List now |
| Dusky Leather Armor | 110 Alliance | 12% (9%) | 99s 75c (70s 63c, +41%) | 32 | List now |
| Greater Adept's Robe | 113 Horde | 11% (8%) | 78s 0c (58s 65c, +33%) | 20 | List now |

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Mote of Magic | 113 Horde | 100% (100%) | 79c (7c, +1029%) | 3654 | List now |
| Lesser Discolored Healing Potion | 114 Horde | 44% (41%) | 8s 72c (78c, +1018%) | 168 | List now |
| Linen Bandage | 117 Neutral | 66% (66%) | 14s 33c (1s 52c, +843%) | 144 | List now |
| Brown Linen Pants | 111 Alliance | 46% (43%) | 25s 87c (3s 48c, +643%) | 81 | List now |
| Practice Lock | 110 Alliance | 100% (100%) | 2g 74s (36s 91c, +643%) | 132 | List now |
| Great Rage Potion | 120 Horde | 31% (29%) | 29s 95c (4s 50c, +566%) | 229 | List now |
| Rockscale Cod | 124 Horde | 44% (38%) | 1s 44c (22c, +555%) | 1492 | List now |
| Giant Clam Scorcho | 114 Horde | 38% (38%) | 37s 40c (6s 26c, +497%) | 238 | List now |
| First Aid Kit | 117 Neutral | 66% (60%) | 27s 87c (4s 79c, +482%) | 75 | List now |
| Elixir of Lesser Defense | 116 Neutral | 30% (30%) | 44s 0c (7s 68c, +473%) | 40 | List now |
| Elixir of Giant Growth | 117 Neutral | 30% (26%) | 56s 0c (9s 94c, +463%) | 215 | List now |
| Greater Magic Wand | 110 Alliance | 71% (61%) | 2g 59s (47s 95c, +441%) | 104 | List now |
| Elixir of Lesser Defense | 121 Neutral | - | 7s 24c (1s 37c, +428%) | 20 | List now |
| Gold Power Core | 124 Horde | 22% (20%) | 18s 43c (3s 68c, +401%) | 410 | List now |
| Silver Skeleton Key | 111 Alliance | 60% (54%) | 3s 54c (71c, +399%) | 364 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 110 Alliance | 100% (100%) | 1s 97c (9g 71s, -100%) | 208 | Hold; buy to craft |
| Flying Tiger Goggles | 110 Alliance | 100% (100%) | 5s 27c (2g 83s, -98%) | 111 | Hold; buy to craft |
| Heavy Linen Gloves | 113 Horde | 100% (100%) | 2s 99c (1g 8s, -97%) | 208 | Hold; buy to craft |
| Rough Copper Vest | 111 Alliance | 100% (100%) | 1s 68c (57s 22c, -97%) | 40 | Hold; buy to craft |
| Light Leather Reagent Bag | 110 Alliance | 100% (100%) | 15s 3c (4g 58s, -97%) | 79 | Hold; buy to craft |
| Fine Leather Tunic | 114 Horde | 100% (100%) | 7s 66c (2g 11s, -96%) | 43 | Hold; buy to craft |
| Copper Chain Pants | 110 Alliance | 100% (100%) | 1s 96c (50s 0c, -96%) | 201 | Hold; buy to craft |
| Lesser Wizard's Robe | 110 Alliance | 100% (100%) | 15s 82c (3g 27s, -95%) | 84 | Hold; buy to craft |
| Lesser Magic Wand | 113 Horde | 100% (100%) | 1s 63c (31s 98c, -95%) | 231 | Hold; buy to craft |
| Heavy Leather Ammo Pouch | 110 Alliance | 22% (100%) | 13s 23c (2g 53s, -95%) | 36 | Hold; buy to craft |
| Embossed Leather Gloves | 111 Alliance | 100% (100%) | 1s 51c (28s 56c, -95%) | 473 | Hold; buy to craft |
| Rough Bronze Leggings | 110 Alliance | 100% (100%) | 6s 33c (1g 10s, -94%) | 253 | Hold; buy to craft |
| Long Silken Cloak | 111 Alliance | 44% (100%) | 43s 74c (7g 31s, -94%) | 32 | Hold; buy to craft |
| Linen Boots | 111 Alliance | 100% (100%) | 2s 67c (42s 91c, -94%) | 73 | Hold; buy to craft |
| Heavy Copper Broadsword | 111 Alliance | 100% (100%) | 14s 7c (2g 25s, -94%) | 25 | Hold; buy to craft |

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
