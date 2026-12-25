# Super Mario Party Superstars

A gameplay mod for **Mario Party Superstars** (Nintendo Switch), game version **1.1.1**. For offline / local play only.

## Install

Your game must be updated to version 1.1.1. Download `atmosphere.zip` and unzip it.

**Switch (Atmosphère)**

1. Copy the `atmosphere` folder to the root of your SD card. **Merge** it with the existing folder, don't replace it.
2. Restart the console and start the game.

**Emulator (Ryujinx)**

1. Open the Ryujinx folder (`File` > `Open Ryujinx Folder`).
2. Copy the `atmosphere` folder into `sdcard` and merge it with the existing one.
3. Start the game.

**Uninstall:** delete `atmosphere/nro_patches/super_mario_party_superstars`.

## What's different

### Item shop

| Item | Coins | Available |
|---|---|---|
| Cursed Dice Block | 5 | always |
| Skeleton Key | 5 | always |
| Mushroom | 7 | always |
| Double Dice | 10 | always |
| Warp Block | 13 | always |
| Chomp Call | 13 | see below |
| Triple Dice | 15 | see below |
| Custom Dice Block | 17 | always |
| Hidden-Block Card | 20 | second half (Woody Woods, second shop) |
| Plunder Chest | 25 | always (Woody Woods, second shop) |
| Golden Pipe | 30 | see below |

| Game length | Triple Dice | Chomp Call | Golden Pipe |
|---|---|---|---|
| 10 turns | from turn 4 | from turn 6 | from turn 7 |
| 15 turns | from turn 5 | from turn 8 | from turn 12 |
| 20 turns | from turn 7 | from turn 10 | from turn 16 |
| 25 turns | from turn 10 | from turn 12 | from turn 21 |
| 30 turns | from turn 12 | from turn 15 | from turn 26 |

- Not every shop sells every item.
- A shop offers up to 6 items. If more are available, they are picked at random each turn, and weaker items show up more often.
- The Golden Pipe is sold on Space Land, Woody Woods and Horror Land. Once available, it is always in stock.

### Item minigames

- Stronger items: every item minigame now has one random strong item, or two if you are in 3rd or 4th place.
- Possible strong items: Hidden-Block Card, Custom Dice Block, Warp Block, Super Warp Block, Chomp Call. For 3rd and 4th place also Boo Bell, Plunder Chest, Double Card, Dueling Glove.
- No Golden Pipe from item minigames or Item Bags.

### Turn order

The result of each end-of-turn minigame sets the turn order for the next turn:

- **Free-for-all:** by placement
- **2 vs. 2:** winners first, losers last
- **1 vs. 3:** the solo player goes first after a win, last after a loss
- Ties and teammates are ordered at random. Coin minigames and draws don't change the order.

### Stars

On Space Land, Woody Woods and Horror Land, the Star moves to the spot farthest away from all players. It never returns to its previous spot. The first Star is still random.

### Spaces

- **Koopa Bank:** deposit 5 coins instead of 3, and 10 instead of 5 during the last 5 turns.
- **Lucky Space:** the half-price Star is replaced by a Boo Bell, at half the chance.
- **Chance Time:** the 3-coin results are gone.
- **Bowser Space:** no more free coins for last place, and no gift if you have no Star to lose.

---

Unofficial fan project, not affiliated with Nintendo. No game files included.
