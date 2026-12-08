# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1796769206). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Tooled Leather Crown | 111 Alliance | - | 21g 74s (2g 9s, +938%) | 56 | List now |
| Draught of Detect Lesser Invisibility | 114 Horde | 100% (100%) | 20s 49c (2s 51c, +716%) | 56 | List now |
| Slitherskin Mackerel | 113 Horde | 90% (90%) | 8s 0c (1s 1c, +692%) | 587 | List now |
| Goretusk Liver Pie | 110 Alliance | 34% (34%) | 7s 44c (1s 6c, +602%) | 179 | List now |
| Great Rage Potion | 111 Alliance | 67% (67%) | 19s 21c (2s 97c, +547%) | 932 | List now |
| Roasted Boar Meat | 123 Alliance | 38% (38%) | 99c (16c, +519%) | 153 | List now |
| Gold Power Core | 113 Horde | 56% (56%) | 23s 2c (3s 87c, +495%) | 947 | List now |
| Rainbow Fin Albacore | 111 Alliance | 64% (64%) | 37c (7c, +429%) | 1073 | List now |
| Redridge Goulash | 123 Alliance | - | 17s 50c (4s 14c, +323%) | 36 | List now |
| Anti-Venom | 123 Alliance | - | 2s 49c (60c, +315%) | 41 | List now |
| Simple Kilt | 110 Alliance | 100% (100%) | 97s 94c (23s 66c, +314%) | 98 | List now |
| Greater Mender's Potion | 113 Horde | 64% (64%) | 9s 99c (2s 60c, +284%) | 1886 | List now |
| Elixir of Minor Spirit | 119 Alliance | 36% (36%) | 8s 39c (2s 19c, +283%) | 35 | List now |
| Rough Boomstick | 110 Alliance | 67% (67%) | 15s 0c (3s 96c, +279%) | 39 | List now |
| Elixir of Fire Power | 110 Alliance | 35% (35%) | 7s 12c (1s 95c, +265%) | 1702 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Fine Leather Tunic | 114 Horde | 100% (100%) | 8s 74c (4g 8s, -98%) | 25 | Hold; buy to craft |
| Silver Rod | 110 Alliance | 100% (100%) | 11s 20c (4g 82s, -98%) | 21 | Hold; buy to craft |
| Embossed Leather Gloves | 111 Alliance | 100% (100%) | 1s 55c (45s 74c, -97%) | 329 | Hold; buy to craft |
| Light Leather Reagent Bag | 110 Alliance | 91% (91%) | 12s 90c (3g 24s, -96%) | 32 | Hold; buy to craft |
| Handstitched Leather Vest | 123 Alliance | 100% (100%) | 2s 34c (50s 6c, -95%) | 21 | Hold; buy to craft |
| Linen Boots | 111 Alliance | 100% (100%) | 2s 99c (54s 86c, -95%) | 64 | Hold; buy to craft |
| Runed Copper Gauntlets | 111 Alliance | 100% (100%) | 2s 50c (27s 32c, -91%) | 40 | Hold; buy to craft |
| Embossed Leather Gloves | 114 Horde | 100% (100%) | 1s 54c (16s 23c, -91%) | 408 | Hold; buy to craft |
| Copper Chain Belt | 110 Alliance | 100% (100%) | 1s 99c (19s 50c, -90%) | 240 | Hold; buy to craft |
| Heavy Quiver | 110 Alliance | 100% (100%) | 24s 85c (2g 13s, -88%) | 52 | Hold; buy to craft |
| Heavy Linen Gloves | 111 Alliance | 100% (100%) | 1s 87c (15s 39c, -88%) | 148 | Hold; buy to craft |
| Spidersilk Boots | 114 Horde | 100% (100%) | 78s 95c (5g 26s, -85%) | 26 | Hold; buy to craft |
| Rough Weightstone | 110 Alliance | 32% (32%) | 10c (48c, -79%) | 139 | Hold; buy to craft |
| Ez-Thro Dynamite | 124 Horde | 31% (31%) | 2s 0c (8s 74c, -77%) | 42 | Hold; buy to craft |
| Truesilver Rod | 110 Alliance | 31% (31%) | 39s 54c (1g 24s, -68%) | 113 | Hold; buy to craft |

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
