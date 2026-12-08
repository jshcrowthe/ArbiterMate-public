# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1796747602). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Goretusk Liver Pie | 110 Alliance | 48% (48%) | 8s 79c (80c, +999%) | 172 | List now |
| Elixir of Defense | 124 Horde | 73% (73%) | 90s 0c (11s 85c, +659%) | 100 | List now |
| Greater Mender's Potion | 120 Horde | 50% (50%) | 9s 0c (1s 34c, +572%) | 113 | List now |
| Thorium Shells | 111 Alliance | 100% (100%) | 2s 0c (31c, +545%) | 42558 | List now |
| Lesser Magic Wand | 110 Alliance | 100% (100%) | 25g 0s (4g 59s, +445%) | 131 | List now |
| Longjaw Mud Snapper | 124 Horde | 50% (50%) | 1s 0c (22c, +355%) | 347 | List now |
| Incense Candle | 114 Horde | 47% (47%) | 3s 29c (89c, +270%) | 219 | List now |
| Gyrochronatom | 124 Horde | 95% (95%) | 80s 0c (22s 46c, +256%) | 70 | List now |
| Transmute: Water to Undeath | 124 Horde | - | 1g 27s (37s 86c, +237%) | 315 | List now |
| Mystic Heavy Armor Kit | 116 Neutral | - | 72s 0c (21s 38c, +237%) | 22 | List now |
| Bronze Tube | 114 Horde | 30% (30%) | 17s 49c (5s 27c, +232%) | 571 | List now |
| Lodestone | 114 Horde | - | 7s 0c (2s 16c, +224%) | 72 | List now |
| Brilliant Smallfish | 110 Alliance | 48% (48%) | 84c (26c, +223%) | 848 | List now |
| Heavy Linen Gloves | 111 Alliance | 100% (100%) | 68s 47c (22s 8c, +210%) | 99 | List now |
| Elixir of Greater Defense | 110 Alliance | 32% (32%) | 59s 0c (19s 4c, +210%) | 532 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Light Leather Reagent Bag | 110 Alliance | - | 16s 99c (4g 65s, -96%) | 22 | Hold; buy to craft |
| Runed Copper Gauntlets | 111 Alliance | 100% (100%) | 1s 80c (42s 22c, -96%) | 25 | Hold; buy to craft |
| Copper Chain Belt | 110 Alliance | - | 2s 0c (21s 1c, -90%) | 221 | Hold; buy to craft |
| Heavy Quiver | 110 Alliance | 100% (100%) | 25s 15c (2g 42s, -90%) | 45 | Hold; buy to craft |
| Truesilver Rod | 110 Alliance | - | 39s 98c (2g 35s, -83%) | 49 | Hold; buy to craft |
| Small Silk Pack | 113 Horde | - | 20s 76c (93s 70c, -78%) | 81 | Hold; buy to craft |
| Sunny Tea | 110 Alliance | - | 46s 0c (89s 73c, -49%) | 184 | Hold; buy to craft |
| First Aid Kit | 116 Neutral | 21% (21%) | 2s 79c (5s 42c, -49%) | 113 | Hold; buy to craft |
| Flank au Poivre | 119 Alliance | - | 23s 95c (46s 37c, -48%) | 304 | Hold; buy to craft |
| Prehistoric Pulled Raptor | 124 Horde | - | 12s 99c (24s 25c, -46%) | 328 | Hold; buy to craft |
| Copper Dagger | 113 Horde | 21% (21%) | 20s 0c (36s 90c, -46%) | 24 | Hold; buy to craft |
| Embossed Leather Cloak | 111 Alliance | 98% (98%) | 1s 71c (3s 12c, -45%) | 47 | Hold; buy to craft |
| Elixir of the Grizzly | 120 Horde | - | 1g 64s (2g 95s, -44%) | 30 | Hold; buy to craft |
| Rough Blasting Powder | 119 Alliance | 16% (16%) | 10c (18c, -44%) | 1274 | Hold; buy to craft |
| Iron Counterweight | 114 Horde | 20% (20%) | 15s 0c (26s 43c, -43%) | 25 | Hold; buy to craft |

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
