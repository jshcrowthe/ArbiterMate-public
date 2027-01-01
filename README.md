# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798770799). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Mote of Magic | 123 Alliance | - | 45s 88c (70c, +6454%) | 79 | List now |
| Anti-Venom | 113 Horde | - | 4s 30c (31c, +1287%) | 606 | List now |
| Rough Bronze Shoulders | 113 Horde | - | 60s 99c (19s 21c, +217%) | 24 | List now |
| Copper Tube | 117 Neutral | - | 5s 0c (2s 12c, +136%) | 24 | List now |
| Silver Contact | 113 Horde | - | 94c (44c, +114%) | 535 | List now |
| Big Iron Bomb | 123 Alliance | - | 47s 49c (23s 36c, +103%) | 66 | List now |
| Transmute: Elemental Fire | 120 Horde | - | 31s 74c (16s 46c, +93%) | 165 | List now |
| Draught of Greater Water Breathing | 114 Horde | - | 27s 99c (16s 46c, +70%) | 85 | List now |
| Silver Rod | 110 Alliance | - | 1g 97s (1g 17s, +69%) | 61 | List now |
| Iron Buckle | 123 Alliance | - (33%) | 4s 99c (2s 99c, +67%) | 128 | List now |
| Silver Skeleton Key | 119 Alliance | - | 95c (61c, +56%) | 38 | List now |
| Mote of Magic | 110 Alliance | - (29%) | 14c (9c, +56%) | 1527 | List now |
| Enchanted Leather | 119 Alliance | - | 4g 70s (3g 2s, +55%) | 68 | List now |
| Hillman's Cloak | 110 Alliance | - | 1g 79s (1g 18s, +52%) | 72 | List now |
| Gooey Spider Cake | 113 Horde | - | 2s 59c (1s 76c, +47%) | 262 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Dry Pork Ribs | 117 Neutral | - | 1s 0c (2s 23c, -55%) | 52 | Hold; buy to craft |
| Spidersilk Boots | 110 Alliance | - (44%) | 85s 11c (1g 66s, -49%) | 24 | Hold; buy to craft |
| Medium Leather | 113 Horde | - (23%) | 1s 86c (3s 27c, -43%) | 1965 | Hold; buy to craft |
| Carrion Surprise | 124 Horde | - | 5s 0c (8s 40c, -40%) | 41 | Hold; buy to craft |
| Filet of Redgill | 113 Horde | - | 76c (1s 18c, -36%) | 57 | Hold; buy to craft |
| Rough Blasting Powder | 113 Horde | - (15%) | 21c (29c, -28%) | 387 | Hold; buy to craft |
| Savory Turtle Stew | 116 Neutral | - | 16s 95c (23s 22c, -27%) | 51 | Hold; buy to craft |
| Cloudy Skyforged Wristguards | 110 Alliance | - | 49s 0c (66s 33c, -26%) | 21 | Hold; buy to craft |
| Mote of Magic | 119 Alliance | - (23%) | 3c (4c, -25%) | 111 | Hold; buy to craft |
| Spiced Wolf Meat | 114 Horde | - | 43c (55c, -22%) | 48 | Hold; buy to craft |
| Transmute: Water to Air | 113 Horde | - | 48s 90c (61s 37c, -20%) | 286 | Hold; buy to craft |
| Cured Thick Hide | 117 Neutral | - | 41s 66c (52s 27c, -20%) | 22 | Hold; buy to craft |
| Minor Healing Potion | 111 Alliance | - (9%) | 4c (5c, -20%) | 742 | Hold; buy to craft |
| Coarse Weightstone | 113 Horde | - (9%) | 3s 13c (3s 90c, -20%) | 106 | Hold; buy to craft |
| Elixir of Minor Strength | 124 Horde | - (21%) | 98c (1s 20c, -18%) | 122 | Hold; buy to craft |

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
