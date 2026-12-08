# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1796765601). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Slitherskin Mackerel | 113 Horde | 90% (90%) | 9s 24c (1s 1c, +815%) | 587 | List now |
| Goretusk Liver Pie | 110 Alliance | 34% (34%) | 7s 60c (1s 6c, +617%) | 179 | List now |
| Greater Mender's Potion | 120 Horde | 50% (50%) | 9s 0c (1s 34c, +572%) | 113 | List now |
| Roasted Boar Meat | 123 Alliance | 38% (38%) | 99c (16c, +519%) | 153 | List now |
| Silver Contact | 110 Alliance | 30% (30%) | 1s 29c (29c, +345%) | 1508 | List now |
| Anti-Venom | 123 Alliance | - | 2s 49c (60c, +315%) | 41 | List now |
| Simple Kilt | 110 Alliance | 100% (100%) | 97s 94c (23s 66c, +314%) | 98 | List now |
| Greater Mender's Potion | 113 Horde | 64% (64%) | 9s 99c (2s 60c, +284%) | 1886 | List now |
| Potion of Beast Slaying | 117 Neutral | - | 1g 89s (52s 65c, +261%) | 56 | List now |
| Swim Speed Potion | 113 Horde | 28% (28%) | 20s 83c (5s 94c, +251%) | 386 | List now |
| Large Seaforium Charge | 111 Alliance | 25% (25%) | 43s 90c (12s 71c, +245%) | 332 | List now |
| Simple Poultice | 111 Alliance | 45% (45%) | 1s 0c (29c, +245%) | 1100 | List now |
| Swim Speed Potion | 116 Neutral | 31% (31%) | 30s 18c (8s 83c, +242%) | 56 | List now |
| Minor Arcane Elixir | 120 Horde | - | 3s 0c (88c, +241%) | 44 | List now |
| Elixir of Minor Strength | 110 Alliance | 34% (34%) | 2s 60c (77c, +238%) | 1034 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Fine Leather Tunic | 114 Horde | 100% (100%) | 8s 74c (4g 8s, -98%) | 25 | Hold; buy to craft |
| Silver Rod | 110 Alliance | 100% (100%) | 11s 39c (4g 82s, -98%) | 21 | Hold; buy to craft |
| Embossed Leather Gloves | 111 Alliance | 100% (100%) | 1s 57c (45s 74c, -97%) | 329 | Hold; buy to craft |
| Linen Boots | 111 Alliance | 100% (100%) | 2s 99c (54s 86c, -95%) | 64 | Hold; buy to craft |
| Runed Copper Gauntlets | 111 Alliance | 100% (100%) | 2s 50c (27s 32c, -91%) | 40 | Hold; buy to craft |
| Embossed Leather Gloves | 114 Horde | 100% (100%) | 1s 57c (16s 23c, -90%) | 408 | Hold; buy to craft |
| Copper Chain Belt | 110 Alliance | 100% (100%) | 1s 99c (19s 50c, -90%) | 240 | Hold; buy to craft |
| Brown Linen Robe | 111 Alliance | 100% (100%) | 2s 0c (18s 76c, -89%) | 63 | Hold; buy to craft |
| Heavy Quiver | 110 Alliance | 100% (100%) | 25s 3c (2g 13s, -88%) | 52 | Hold; buy to craft |
| Heavy Linen Gloves | 111 Alliance | 100% (100%) | 1s 87c (15s 39c, -88%) | 148 | Hold; buy to craft |
| Spidersilk Boots | 114 Horde | 100% (100%) | 78s 95c (5g 26s, -85%) | 26 | Hold; buy to craft |
| Ez-Thro Dynamite | 124 Horde | 31% (31%) | 2s 0c (8s 74c, -77%) | 42 | Hold; buy to craft |
| Truesilver Rod | 110 Alliance | 31% (31%) | 39s 54c (1g 24s, -68%) | 113 | Hold; buy to craft |
| Spiced Wolf Meat | 117 Neutral | 32% (32%) | 1s 0c (3s 15c, -68%) | 65 | Hold; buy to craft |
| Small Silk Pack | 113 Horde | 100% (100%) | 21s 29c (62s 31c, -66%) | 143 | Hold; buy to craft |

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
