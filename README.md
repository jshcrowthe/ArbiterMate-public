# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798803202). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Gingerbread Cookie | 123 Alliance | - (51%) | 50s 84c (3s 7c, +1556%) | 197 | List now |
| Copper Tube | 117 Neutral | - | 20s 0c (2s 84c, +604%) | 25 | List now |
| Red Linen Vest | 113 Horde | - (36%) | 22s 0c (3s 63c, +506%) | 30 | List now |
| Great Rage Potion | 119 Alliance | - (30%) | 13s 49c (2s 26c, +497%) | 228 | List now |
| Anti-Venom | 113 Horde | - (70%) | 2s 0c (38c, +426%) | 631 | List now |
| Shadow Goggles | 123 Alliance | - | 99s 98c (20s 10c, +397%) | 27 | List now |
| Spotted Yellowtail | 116 Neutral | - (27%) | 8s 79c (1s 85c, +375%) | 567 | List now |
| Mithril Spurs | 124 Horde | - (90%) | 41s 64c (9s 22c, +352%) | 135 | List now |
| Gem-studded Leather Belt | 110 Alliance | - (100%) | 31g 87s (7g 41s, +330%) | 39 | List now |
| Lesser Mana Potion | 117 Neutral | - (86%) | 10s 72c (2s 53c, +324%) | 116 | List now |
| Goldthorn Tea | 113 Horde | - (32%) | 4s 92c (1s 22c, +303%) | 3365 | List now |
| Minor Wizard Oil | 117 Neutral | - (31%) | 25s 99c (6s 64c, +291%) | 22 | List now |
| Simple Kilt | 124 Horde | - (26%) | 9s 75c (2s 66c, +267%) | 76 | List now |
| Filet of Redgill | 123 Alliance | - (100%) | 2s 52c (69c, +265%) | 734 | List now |
| Silver Bar | 116 Neutral | - (50%) | 69s 72c (21s 22c, +229%) | 85 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Embossed Leather Gloves | 124 Horde | - | 3s 50c (2g 42s, -99%) | 123 | Hold; buy to craft |
| Rough Weightstone | 114 Horde | - (73%) | 5c (2s 6c, -98%) | 3123 | Hold; buy to craft |
| Golden Scale Bracers | 111 Alliance | - (100%) | 17s 54c (7g 12s, -98%) | 230 | Hold; buy to craft |
| Linen Reagent Bag | 110 Alliance | - (100%) | 6s 29c (2g 38s, -97%) | 28 | Hold; buy to craft |
| Handstitched Linen Britches | 114 Horde | - (100%) | 2s 30c (70s 80c, -97%) | 41 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (100%) | 1s 83c (52s 41c, -97%) | 128 | Hold; buy to craft |
| Mote of Magic | 123 Alliance | - (100%) | 17c (3s 69c, -95%) | 251 | Hold; buy to craft |
| Brown Linen Robe | 114 Horde | - (100%) | 1s 64c (35s 50c, -95%) | 86 | Hold; buy to craft |
| Embossed Leather Gloves | 113 Horde | - (100%) | 1s 79c (34s 22c, -95%) | 164 | Hold; buy to craft |
| Woolen Bag | 110 Alliance | - (85%) | 3s 92c (73s 76c, -95%) | 93 | Hold; buy to craft |
| Quickdraw Quiver | 110 Alliance | - (100%) | 22s 78c (2g 93s, -92%) | 24 | Hold; buy to craft |
| Red Linen Bag | 110 Alliance | - (100%) | 3s 95c (38s 94c, -90%) | 183 | Hold; buy to craft |
| Silvered Bronze Gauntlets | 110 Alliance | - | 15s 14c (1g 25s, -88%) | 59 | Hold; buy to craft |
| Fine Leather Pants | 110 Alliance | - (100%) | 36s 63c (2g 96s, -88%) | 25 | Hold; buy to craft |
| Baked Salmon | 117 Neutral | - (100%) | 17s 41c (1g 17s, -85%) | 275 | Hold; buy to craft |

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
