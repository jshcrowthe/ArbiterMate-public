# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798810398). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Gingerbread Cookie | 123 Alliance | - (79%) | 27s 52c (3s 10c, +788%) | 202 | List now |
| Bristle Whisker Catfish | 113 Horde | - (42%) | 80c (10c, +700%) | 1836 | List now |
| Rockscale Cod | 119 Alliance | - | 1s 0c (13c, +669%) | 307 | List now |
| Copper Tube | 117 Neutral | - | 20s 0c (2s 84c, +604%) | 25 | List now |
| Red Linen Vest | 113 Horde | - (36%) | 22s 0c (3s 63c, +506%) | 30 | List now |
| Great Rage Potion | 119 Alliance | - (30%) | 13s 49c (2s 26c, +497%) | 228 | List now |
| Silver Bar | 116 Neutral | - (50%) | 1g 11s (21s 22c, +424%) | 85 | List now |
| Spotted Yellowtail | 116 Neutral | - (27%) | 8s 79c (1s 85c, +375%) | 567 | List now |
| Anti-Venom | 113 Horde | - (61%) | 2s 14c (47c, +355%) | 663 | List now |
| Gyrochronatom | 113 Horde | - (20%) | 38s 94c (8s 57c, +354%) | 914 | List now |
| Plain Ol' Paletusk | 119 Alliance | - (23%) | 15s 0c (3s 43c, +337%) | 574 | List now |
| Shadow Goggles | 123 Alliance | - (33%) | 99s 98c (22s 96c, +335%) | 28 | List now |
| Gem-studded Leather Belt | 110 Alliance | - (100%) | 31g 87s (7g 41s, +330%) | 39 | List now |
| Mithril Spurs | 124 Horde | - (83%) | 38s 98c (9s 44c, +313%) | 136 | List now |
| Minor Wizard Oil | 117 Neutral | - (31%) | 25s 99c (6s 64c, +291%) | 22 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 124 Horde | - (100%) | 2s 20c (16g 41s, -100%) | 61 | Hold; buy to craft |
| Embossed Leather Gloves | 124 Horde | - (100%) | 3s 50c (2g 39s, -99%) | 125 | Hold; buy to craft |
| Golden Scale Bracers | 111 Alliance | - (100%) | 17s 54c (7g 12s, -98%) | 230 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | - (60%) | 6c (2s 0c, -97%) | 3230 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 29c (64s 71c, -96%) | 45 | Hold; buy to craft |
| Linen Reagent Bag | 110 Alliance | - (100%) | 6s 24c (1g 50s, -96%) | 45 | Hold; buy to craft |
| Brown Linen Robe | 114 Horde | - (100%) | 1s 50c (35s 50c, -96%) | 86 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (86%) | 2s 0c (38s 25c, -95%) | 178 | Hold; buy to craft |
| Woolen Bag | 110 Alliance | - (72%) | 4s 89c (70s 93c, -93%) | 97 | Hold; buy to craft |
| Embossed Leather Gloves | 113 Horde | - (100%) | 1s 76c (21s 11c, -92%) | 275 | Hold; buy to craft |
| Mote of Magic | 123 Alliance | - (100%) | 32c (3s 65c, -91%) | 258 | Hold; buy to craft |
| Red Linen Bag | 110 Alliance | - (100%) | 3s 68c (37s 99c, -90%) | 188 | Hold; buy to craft |
| Quickdraw Quiver | 110 Alliance | - (100%) | 22s 80c (1g 98s, -89%) | 37 | Hold; buy to craft |
| Silvered Bronze Gauntlets | 110 Alliance | - | 15s 14c (1g 25s, -88%) | 59 | Hold; buy to craft |
| Fine Leather Pants | 110 Alliance | - (100%) | 35s 48c (2g 86s, -88%) | 26 | Hold; buy to craft |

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
