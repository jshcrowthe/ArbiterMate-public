# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798824823). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Mithril Spurs | 113 Horde | 53% (53%) | 41s 88c (3s 38c, +1139%) | 386 | List now |
| Lesser Magic Wand | 114 Horde | - (100%) | 2g 28s (21s 6c, +987%) | 257 | List now |
| Enchanted Lute | 119 Alliance | - (69%) | 15s 59c (1s 50c, +939%) | 225 | List now |
| Silver Skeleton Key | 110 Alliance | 32% (32%) | 7s 90c (83c, +852%) | 364 | List now |
| Savory Deviate Delight | 124 Horde | - (25%) | 40s 0c (5s 61c, +613%) | 280 | List now |
| Coarse Grinding Stone | 116 Neutral | - (43%) | 57s 0c (8s 39c, +579%) | 23 | List now |
| Thick Armor Kit | 116 Neutral | - (61%) | 2g 39s (38s 27c, +527%) | 37 | List now |
| Hillman's Shoulders | 113 Horde | - (100%) | 3g 38s (59s 5c, +474%) | 380 | List now |
| Rockscale Cod | 119 Alliance | - (42%) | 80c (16c, +400%) | 326 | List now |
| Black Silk Pack | 113 Horde | - (26%) | 5g 20s (1g 5s, +394%) | 129 | List now |
| Healing Potion | 113 Horde | 27% (27%) | 4s 59c (93c, +394%) | 1025 | List now |
| Red Mageweave Bag | 113 Horde | - (29%) | 9g 81s (2g 2s, +384%) | 113 | List now |
| Sulfuric Acid | 120 Horde | 45% (45%) | 32s 15c (6s 84c, +370%) | 492 | List now |
| Silver Bar | 116 Neutral | - (46%) | 99s 19c (22s 12c, +348%) | 86 | List now |
| Shadow Goggles | 123 Alliance | - (33%) | 99s 98c (22s 96c, +335%) | 28 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 124 Horde | - (100%) | 2s 0c (16g 14s, -100%) | 62 | Hold; buy to craft |
| Embossed Leather Gloves | 124 Horde | - (100%) | 3s 50c (2g 39s, -99%) | 125 | Hold; buy to craft |
| Golden Scale Bracers | 111 Alliance | - (100%) | 16s 83c (6g 86s, -98%) | 239 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | - (49%) | 6c (1s 98c, -97%) | 3258 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 28c (64s 71c, -96%) | 45 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (81%) | 2s 0c (35s 61c, -94%) | 192 | Hold; buy to craft |
| Linen Reagent Bag | 110 Alliance | - (100%) | 6s 20c (1g 6s, -94%) | 65 | Hold; buy to craft |
| Copper Modulator | 116 Neutral | - (75%) | 1s 0c (15s 97c, -94%) | 65 | Hold; buy to craft |
| Woolen Bag | 110 Alliance | - (67%) | 4s 54c (67s 66c, -93%) | 102 | Hold; buy to craft |
| Brown Linen Robe | 114 Horde | - (100%) | 2s 40c (32s 68c, -93%) | 94 | Hold; buy to craft |
| Embossed Leather Gloves | 113 Horde | - (100%) | 1s 77c (20s 57c, -91%) | 283 | Hold; buy to craft |
| Dark Leather Cloak | 110 Alliance | - (100%) | 6s 72c (71s 22c, -91%) | 101 | Hold; buy to craft |
| Red Linen Bag | 110 Alliance | - (100%) | 3s 2c (31s 85c, -91%) | 228 | Hold; buy to craft |
| Gem-studded Leather Belt | 110 Alliance | - (100%) | 87s 11c (7g 9s, -88%) | 41 | Hold; buy to craft |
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
