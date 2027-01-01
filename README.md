# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798821206). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Silver Skeleton Key | 110 Alliance | 34% (34%) | 8s 7c (74c, +991%) | 359 | List now |
| Rockscale Cod | 111 Alliance | 42% (42%) | 82c (9c, +811%) | 3042 | List now |
| Rockscale Cod | 119 Alliance | - | 1s 0c (13c, +669%) | 307 | List now |
| Savory Deviate Delight | 124 Horde | - (25%) | 40s 0c (5s 61c, +613%) | 280 | List now |
| Copper Tube | 117 Neutral | - | 20s 0c (2s 84c, +604%) | 25 | List now |
| Great Rage Potion | 119 Alliance | - (30%) | 13s 49c (2s 26c, +497%) | 228 | List now |
| Green Silken Shoulders | 111 Alliance | - (100%) | 3g 73s (64s 81c, +476%) | 101 | List now |
| Black Silk Pack | 113 Horde | - (26%) | 5g 20s (1g 5s, +394%) | 129 | List now |
| Red Mageweave Bag | 113 Horde | - (29%) | 9g 81s (2g 2s, +384%) | 113 | List now |
| Anti-Venom | 113 Horde | - (61%) | 2s 25c (47c, +379%) | 663 | List now |
| Sulfuric Acid | 120 Horde | 47% (47%) | 30s 25c (6s 61c, +358%) | 488 | List now |
| Heavy Armor Kit | 110 Alliance | 26% (26%) | 37s 68c (8s 36c, +351%) | 449 | List now |
| Silver Bar | 116 Neutral | - (46%) | 99s 19c (22s 12c, +348%) | 86 | List now |
| Shadow Goggles | 123 Alliance | - (33%) | 99s 98c (22s 96c, +335%) | 28 | List now |
| Spotted Yellowtail | 116 Neutral | - (25%) | 8s 58c (1s 98c, +333%) | 578 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Embossed Leather Gloves | 124 Horde | - (100%) | 3s 50c (2g 39s, -99%) | 125 | Hold; buy to craft |
| Golden Scale Bracers | 111 Alliance | - (100%) | 16s 50c (7g 3s, -98%) | 233 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | - (52%) | 6c (1s 98c, -97%) | 3249 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 29c (64s 71c, -96%) | 45 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (81%) | 2s 0c (35s 61c, -94%) | 192 | Hold; buy to craft |
| Linen Reagent Bag | 110 Alliance | - (100%) | 6s 20c (1g 6s, -94%) | 65 | Hold; buy to craft |
| Copper Modulator | 116 Neutral | - (75%) | 1s 0c (15s 97c, -94%) | 65 | Hold; buy to craft |
| Woolen Bag | 110 Alliance | - (67%) | 4s 54c (67s 66c, -93%) | 102 | Hold; buy to craft |
| Brown Linen Robe | 114 Horde | - (100%) | 2s 40c (32s 68c, -93%) | 94 | Hold; buy to craft |
| Embossed Leather Gloves | 113 Horde | - (100%) | 1s 77c (20s 57c, -91%) | 283 | Hold; buy to craft |
| Red Linen Bag | 110 Alliance | - (100%) | 3s 2c (33s 74c, -91%) | 214 | Hold; buy to craft |
| Dark Leather Cloak | 110 Alliance | - (100%) | 6s 72c (71s 22c, -91%) | 101 | Hold; buy to craft |
| Gem-studded Leather Belt | 110 Alliance | - (100%) | 87s 11c (7g 9s, -88%) | 41 | Hold; buy to craft |
| Fine Leather Pants | 110 Alliance | - (100%) | 35s 48c (2g 86s, -88%) | 26 | Hold; buy to craft |
| Quickdraw Quiver | 110 Alliance | - (100%) | 22s 79c (1g 81s, -87%) | 41 | Hold; buy to craft |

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
