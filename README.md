# ArbiterMate

The public side of [ArbiterMate](https://github.com/jshcrowthe/ArbiterMate): the companion app's releases, and the hourly auction house sales feed it reads.

## Markets now

<!-- markets -->
Crafted items across 15 WoW Forever auction houses, from the hourly feed (unix time 1798781601). Prices are the average sale price over the last six hours, against the week's. Markets selling under 20 a day are left out.

### Heating up

No market is swinging well over its usual.

### Prices up

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Anti-Venom | 113 Horde | - | 4s 30c (31c, +1287%) | 606 | List now |
| Crimson Silk Pantaloons | 113 Horde | - | 20g 17s (1g 52s, +1227%) | 78 | List now |
| Golden Scale Bracers | 111 Alliance | - | 123g 19s (10g 55s, +1067%) | 154 | List now |
| Green Firework | 120 Horde | - | 50s 0c (7s 26c, +589%) | 22 | List now |
| Filet of Redgill | 123 Alliance | - (100%) | 4s 7c (69c, +490%) | 734 | List now |
| Rainbow Fin Albacore | 111 Alliance | - (70%) | 66c (14c, +371%) | 968 | List now |
| Undermine Clam Chowder | 120 Horde | - | 8s 0c (1s 97c, +306%) | 35 | List now |
| Lesser Invisibility Potion | 114 Horde | - (68%) | 8s 44c (2s 14c, +294%) | 351 | List now |
| Silver Skeleton Key | 117 Neutral | - (100%) | 8s 0c (2s 9c, +283%) | 36 | List now |
| Rough Bronze Shoulders | 113 Horde | - | 60s 99c (19s 21c, +217%) | 24 | List now |
| Heavy Grinding Stone | 110 Alliance | - (57%) | 32s 48c (11s 97c, +171%) | 361 | List now |
| Golden Scale Bracers | 124 Horde | - | 50s 0c (19s 22c, +160%) | 23 | List now |
| Heavy Mithril Shoulder | 111 Alliance | - | 1g 7s (43s 10c, +150%) | 54 | List now |
| Elixir of Greater Agility | 119 Alliance | - | 42s 0c (17s 98c, +134%) | 26 | List now |
| Greater Mender's Potion | 123 Alliance | - | 4s 99c (2s 14c, +133%) | 219 | List now |

### Prices down

| Item | Auction house | Swing an hour (week) | Sells at (week) | Sold a day | Do |
|---|---|---|---|---|---|
| Rough Weightstone | 114 Horde | - | 5c (2s 7c, -98%) | 3107 | Hold; buy to craft |
| Lesser Magic Wand | 110 Alliance | - (100%) | 1s 65c (65s 89c, -97%) | 101 | Hold; buy to craft |
| Woolen Bag | 110 Alliance | - | 3s 73c (87s 10c, -96%) | 78 | Hold; buy to craft |
| Embossed Leather Gloves | 113 Horde | - (100%) | 2s 7c (36s 78c, -94%) | 152 | Hold; buy to craft |
| Quickdraw Quiver | 110 Alliance | - | 22s 80c (3g 5s, -93%) | 23 | Hold; buy to craft |
| Red Linen Bag | 110 Alliance | - (100%) | 3s 35c (41s 62c, -92%) | 170 | Hold; buy to craft |
| Dark Leather Cloak | 110 Alliance | - | 6s 89c (76s 2c, -91%) | 94 | Hold; buy to craft |
| Fine Leather Pants | 110 Alliance | - (100%) | 37s 49c (3g 18s, -88%) | 23 | Hold; buy to craft |
| Silver Rod | 110 Alliance | - | 14s 0c (1g 17s, -88%) | 61 | Hold; buy to craft |
| Baked Salmon | 117 Neutral | - (100%) | 17s 42c (1g 37s, -87%) | 228 | Hold; buy to craft |
| Small Silk Pack | 110 Alliance | - (100%) | 21s 52c (92s 10c, -77%) | 92 | Hold; buy to craft |
| Azure Silk Hood | 110 Alliance | - | 16s 92c (66s 89c, -75%) | 130 | Hold; buy to craft |
| Hillman's Shoulders | 110 Alliance | - | 17s 0c (51s 92c, -67%) | 186 | Hold; buy to craft |
| Mote of Magic | 119 Alliance | - (27%) | 1c (3c, -67%) | 121 | Hold; buy to craft |
| Bolt of Runecloth | 125 Neutral | - | 32s 0c (87s 34c, -63%) | 23 | Hold; buy to craft |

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
