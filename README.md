# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1796740401). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Transmute: Water to Undeath | 124 Horde | - | 1g 79s (33s 6c, +441%) | 299 | List now |
| Gyrochronatom | 124 Horde | 95% (95%) | 80s 42c (22s 46c, +258%) | 70 | List now |
| Filet of Redgill | 114 Horde | 100% (100%) | 57c (16c, +256%) | 8731 | List now |
| Mystic Heavy Armor Kit | 116 Neutral | - | 72s 0c (21s 38c, +237%) | 22 | List now |
| Lodestone | 114 Horde | - | 7s 0c (2s 16c, +224%) | 72 | List now |
| Cured Thick Hide | 124 Horde | - | 49s 87c (18s 65c, +167%) | 106 | List now |
| Embossed Leather Gloves | 114 Horde | 100% (100%) | 65s 34c (25s 31c, +158%) | 252 | List now |
| Spider Sausage | 111 Alliance | - | 10s 0c (3s 98c, +151%) | 108 | List now |
| Transmute: Earth to Life | 123 Alliance | - | 3g 25s (1g 32s, +145%) | 61 | List now |
| Lesser Mana Oil | 116 Neutral | - | 77s 77c (32s 55c, +139%) | 26 | List now |
| Slitherskin Mackerel | 120 Horde | - | 45c (22c, +105%) | 69 | List now |
| Wildvine Potion | 113 Horde | 69% (69%) | 26s 1c (13s 19c, +97%) | 137 | List now |
| Minor Spellblasting Potion | 110 Alliance | - | 3s 99c (2s 10c, +90%) | 96 | List now |
| Elixir of Minor Force | 120 Horde | 33% (33%) | 99c (53c, +87%) | 179 | List now |
| Minor Troll's Blood Elixir | 110 Alliance | 26% (26%) | 3s 86c (2s 16c, +79%) | 202 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Light Leather Reagent Bag | 110 Alliance | - | 16s 99c (4g 65s, -96%) | 22 | Hold; buy to craft |
| Heavy Quiver | 110 Alliance | 100% (100%) | 20s 90c (3g 12s, -93%) | 34 | Hold; buy to craft |
| Copper Chain Belt | 110 Alliance | - | 2s 0c (21s 1c, -90%) | 221 | Hold; buy to craft |
| Truesilver Rod | 110 Alliance | - | 39s 98c (2g 35s, -83%) | 49 | Hold; buy to craft |
| Small Silk Pack | 113 Horde | - | 20s 76c (93s 70c, -78%) | 81 | Hold; buy to craft |
| Sunny Tea | 110 Alliance | - | 46s 0c (89s 73c, -49%) | 184 | Hold; buy to craft |
| Prehistoric Pulled Raptor | 124 Horde | - | 12s 99c (24s 61c, -47%) | 318 | Hold; buy to craft |
| Elixir of the Grizzly | 120 Horde | - | 1g 64s (2g 95s, -44%) | 30 | Hold; buy to craft |
| Rough Blasting Powder | 119 Alliance | 19% (19%) | 10c (18c, -44%) | 1251 | Hold; buy to craft |
| Great Rage Potion | 117 Neutral | 38% (38%) | 3s 21c (5s 58c, -42%) | 93 | Hold; buy to craft |
| Ez-Thro Dynamite II | 116 Neutral | - | 16s 0c (27s 20c, -41%) | 46 | Hold; buy to craft |
| Crafted Solid Shot | 119 Alliance | - | 5c (8c, -38%) | 8600 | Hold; buy to craft |
| Spiced Chili Crab | 116 Neutral | - | 18s 99c (28s 76c, -34%) | 45 | Hold; buy to craft |
| Raging Raptor Ribs | 114 Horde | 19% (19%) | 4s 21c (6s 7c, -31%) | 160 | Hold; buy to craft |
| Azure Gustwoven Bracers | 113 Horde | 40% (40%) | 33s 51c (47s 48c, -29%) | 23 | Hold; buy to craft |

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
