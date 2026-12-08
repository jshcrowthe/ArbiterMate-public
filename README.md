# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1796751200). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Goretusk Liver Pie | 110 Alliance | 48% (48%) | 8s 79c (80c, +999%) | 172 | List now |
| Elixir of Defense | 124 Horde | 73% (73%) | 90s 0c (11s 85c, +659%) | 100 | List now |
| Greater Mender's Potion | 120 Horde | 50% (50%) | 9s 0c (1s 34c, +572%) | 113 | List now |
| Slitherskin Mackerel | 113 Horde | 97% (97%) | 5s 45c (89c, +512%) | 577 | List now |
| Silver Contact | 110 Alliance | 29% (29%) | 1s 45c (29c, +400%) | 1498 | List now |
| Longjaw Mud Snapper | 124 Horde | 44% (44%) | 97c (24c, +304%) | 359 | List now |
| Fire Oil | 120 Horde | 59% (59%) | 1s 24c (33c, +276%) | 355 | List now |
| Incense Candle | 114 Horde | 47% (47%) | 3s 29c (89c, +270%) | 219 | List now |
| Gyrochronatom | 124 Horde | 95% (95%) | 80s 0c (22s 46c, +256%) | 70 | List now |
| Minor Arcane Elixir | 120 Horde | - | 3s 0c (88c, +241%) | 44 | List now |
| Transmute: Water to Undeath | 124 Horde | - | 1g 27s (37s 86c, +237%) | 315 | List now |
| Mystic Heavy Armor Kit | 116 Neutral | - | 72s 0c (21s 38c, +237%) | 22 | List now |
| Bronze Tube | 114 Horde | 30% (30%) | 17s 49c (5s 27c, +232%) | 571 | List now |
| Brilliant Smallfish | 110 Alliance | 47% (47%) | 78c (26c, +200%) | 851 | List now |
| Filet of Redgill | 114 Horde | 92% (92%) | 48c (16c, +200%) | 8737 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Lesser Magic Wand | 110 Alliance | 100% (100%) | 1s 34c (3g 62s, -100%) | 166 | Hold; buy to craft |
| Embossed Leather Gloves | 111 Alliance | 100% (100%) | 1s 60c (53s 66c, -97%) | 279 | Hold; buy to craft |
| Light Leather Reagent Bag | 110 Alliance | - | 16s 99c (4g 65s, -96%) | 22 | Hold; buy to craft |
| Runed Copper Gauntlets | 111 Alliance | 100% (100%) | 1s 97c (37s 96c, -95%) | 28 | Hold; buy to craft |
| Copper Chain Belt | 110 Alliance | 100% (100%) | 2s 5c (20s 84c, -90%) | 223 | Hold; buy to craft |
| Heavy Quiver | 110 Alliance | 100% (100%) | 25s 15c (2g 42s, -90%) | 45 | Hold; buy to craft |
| Truesilver Rod | 110 Alliance | - | 39s 98c (2g 35s, -83%) | 49 | Hold; buy to craft |
| Spiced Wolf Meat | 117 Neutral | 37% (37%) | 1s 0c (3s 79c, -74%) | 50 | Hold; buy to craft |
| Small Silk Pack | 113 Horde | 100% (100%) | 20s 83c (69s 64c, -70%) | 121 | Hold; buy to craft |
| SAF-T Dynamite | 119 Alliance | - | 3s 0c (7s 69c, -61%) | 98 | Hold; buy to craft |
| Minor Mana Potion | 111 Alliance | 35% (35%) | 19c (45c, -58%) | 104 | Hold; buy to craft |
| Lesser Mageblood Elixir | 117 Neutral | 18% (18%) | 12s 74c (26s 86c, -53%) | 36 | Hold; buy to craft |
| First Aid Kit | 116 Neutral | 21% (21%) | 2s 79c (5s 42c, -49%) | 113 | Hold; buy to craft |
| Sunny Tea | 110 Alliance | - | 46s 0c (87s 6c, -47%) | 196 | Hold; buy to craft |
| Prehistoric Pulled Raptor | 124 Horde | - | 12s 99c (24s 25c, -46%) | 328 | Hold; buy to craft |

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
