# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798832001). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 114 Horde | - (100%) | 2g 28s (21s 6c, +987%) | 257 | List now |
| Mithril Spurs | 113 Horde | 53% (53%) | 33s 87c (3s 38c, +902%) | 386 | List now |
| Enchanted Lute | 119 Alliance | - (56%) | 15s 83c (2s 22c, +613%) | 237 | List now |
| Silver Skeleton Key | 110 Alliance | 30% (30%) | 7s 67c (1s 17c, +556%) | 383 | List now |
| Draught of Dream Vision | 111 Alliance | - (34%) | 49s 0c (7s 73c, +534%) | 65 | List now |
| Thick Armor Kit | 116 Neutral | - (61%) | 2g 39s (38s 27c, +527%) | 37 | List now |
| Rough Sharpening Stone | 113 Horde | 42% (42%) | 25c (4c, +525%) | 839 | List now |
| Hillman's Shoulders | 113 Horde | - (100%) | 3g 38s (59s 5c, +474%) | 380 | List now |
| Gold Bar | 121 Neutral | - (61%) | 1g 50s (32s 65c, +359%) | 47 | List now |
| Elixir of Minor Fortitude | 120 Horde | - (35%) | 1s 48c (33c, +348%) | 224 | List now |
| Silver Bar | 116 Neutral | - (46%) | 99s 19c (22s 12c, +348%) | 86 | List now |
| Healing Potion | 113 Horde | 28% (28%) | 3s 87c (94c, +312%) | 1029 | List now |
| Goldthorn Tea | 110 Alliance | - (19%) | 8s 47c (2s 11c, +301%) | 749 | List now |
| Greater Healing Potion | 116 Neutral | - (67%) | 22s 97c (5s 74c, +300%) | 199 | List now |
| Minor Healing Potion | 119 Alliance | - (21%) | 20c (5c, +300%) | 334 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 124 Horde | - (100%) | 2s 2c (14g 10s, -100%) | 71 | Hold; buy to craft |
| Golden Scale Bracers | 111 Alliance | - (100%) | 16s 83c (6g 86s, -98%) | 239 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | - (46%) | 6c (1s 98c, -97%) | 3259 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 44c (60s 81c, -96%) | 48 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (81%) | 2s 0c (35s 61c, -94%) | 192 | Hold; buy to craft |
| Linen Reagent Bag | 110 Alliance | - (100%) | 6s 20c (1g 6s, -94%) | 65 | Hold; buy to craft |
| Woolen Bag | 110 Alliance | - (64%) | 3s 97c (62s 48c, -94%) | 111 | Hold; buy to craft |
| Brown Linen Robe | 114 Horde | - (96%) | 2s 26c (31s 43c, -93%) | 98 | Hold; buy to craft |
| Dark Leather Cloak | 110 Alliance | - (100%) | 6s 72c (71s 22c, -91%) | 101 | Hold; buy to craft |
| Embossed Leather Gloves | 113 Horde | - (100%) | 1s 66c (14s 64c, -89%) | 412 | Hold; buy to craft |
| Red Linen Bag | 110 Alliance | 100% (100%) | 3s 22c (27s 98c, -88%) | 264 | Hold; buy to craft |
| Fine Leather Pants | 110 Alliance | - (100%) | 35s 40c (2g 60s, -86%) | 29 | Hold; buy to craft |
| Bolt of Woolen Cloth | 121 Neutral | - | 2s 0c (13s 27c, -85%) | 24 | Hold; buy to craft |
| Crimson Silk Pantaloons | 113 Horde | - (100%) | 24s 87c (1g 45s, -83%) | 82 | Hold; buy to craft |
| Boiled Clams | 116 Neutral | - (30%) | 1s 0c (5s 59c, -82%) | 294 | Hold; buy to craft |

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
