# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1796754806). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Slitherskin Mackerel | 113 Horde | 97% (97%) | 9s 86c (89c, +1008%) | 577 | List now |
| Goretusk Liver Pie | 110 Alliance | 42% (42%) | 7s 98c (96c, +731%) | 176 | List now |
| Greater Mender's Potion | 120 Horde | 50% (50%) | 9s 0c (1s 34c, +572%) | 113 | List now |
| Swim Speed Potion | 113 Horde | 32% (32%) | 25s 66c (5s 71c, +349%) | 378 | List now |
| Silver Contact | 110 Alliance | 30% (30%) | 1s 29c (29c, +345%) | 1508 | List now |
| Longjaw Mud Snapper | 124 Horde | 41% (41%) | 97c (25c, +288%) | 363 | List now |
| Incense Candle | 114 Horde | 47% (47%) | 3s 29c (89c, +270%) | 219 | List now |
| Gyrochronatom | 124 Horde | 95% (95%) | 80s 0c (22s 46c, +256%) | 70 | List now |
| Minor Arcane Elixir | 120 Horde | - | 3s 0c (88c, +241%) | 44 | List now |
| Transmute: Water to Undeath | 124 Horde | - | 1g 27s (37s 86c, +237%) | 315 | List now |
| Mystic Heavy Armor Kit | 116 Neutral | - | 72s 0c (21s 38c, +237%) | 22 | List now |
| Bronze Tube | 114 Horde | 30% (30%) | 17s 49c (5s 27c, +232%) | 571 | List now |
| Succulent Pork Ribs | 110 Alliance | 30% (30%) | 6s 82c (2s 13c, +220%) | 181 | List now |
| Filet of Redgill | 114 Horde | 85% (85%) | 48c (16c, +200%) | 8738 | List now |
| Lesser Spellblasting Potion | 110 Alliance | - | 13s 99c (5s 12c, +173%) | 28 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Fine Leather Tunic | 114 Horde | 100% (100%) | 9s 6c (4g 25s, -98%) | 24 | Hold; buy to craft |
| Embossed Leather Gloves | 111 Alliance | 100% (100%) | 1s 60c (53s 66c, -97%) | 279 | Hold; buy to craft |
| Light Leather Reagent Bag | 110 Alliance | - | 16s 99c (4g 65s, -96%) | 22 | Hold; buy to craft |
| Potion of Beast Slaying | 123 Alliance | - | 1s 0c (24s 93c, -96%) | 80 | Hold; buy to craft |
| Linen Boots | 111 Alliance | 100% (100%) | 2s 98c (62s 27c, -95%) | 56 | Hold; buy to craft |
| Runed Copper Gauntlets | 111 Alliance | 100% (100%) | 2s 6c (37s 96c, -95%) | 28 | Hold; buy to craft |
| Embossed Leather Gloves | 114 Horde | 100% (100%) | 1s 59c (20s 75c, -92%) | 312 | Hold; buy to craft |
| Dragonbreath Chili | 116 Neutral | - | 4s 99c (59s 84c, -92%) | 67 | Hold; buy to craft |
| Copper Chain Belt | 110 Alliance | 100% (100%) | 2s 5c (20s 84c, -90%) | 223 | Hold; buy to craft |
| Heavy Linen Gloves | 111 Alliance | 100% (100%) | 1s 86c (18s 66c, -90%) | 119 | Hold; buy to craft |
| Heavy Quiver | 110 Alliance | 100% (100%) | 25s 15c (2g 42s, -90%) | 45 | Hold; buy to craft |
| Brown Linen Robe | 111 Alliance | 100% (100%) | 2s 0c (18s 76c, -89%) | 63 | Hold; buy to craft |
| Truesilver Rod | 110 Alliance | - | 39s 41c (2g 20s, -82%) | 53 | Hold; buy to craft |
| Small Silk Pack | 113 Horde | 100% (100%) | 20s 91c (69s 64c, -70%) | 121 | Hold; buy to craft |
| Spiced Wolf Meat | 117 Neutral | 32% (32%) | 1s 0c (3s 15c, -68%) | 65 | Hold; buy to craft |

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
