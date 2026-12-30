> [!CAUTION]
> # 🛑 DO NOT CONTACT ME IN GAME ABOUT THIRD-PARTY CONTENT OR ADD-ONS 🛑
> **This means no tells, no party chat, no linkshell chat. Do not bring it up in game at all.**

# SellNPC

A Windower 4 addon for Final Fantasy XI that sells items to NPC vendors for you. Sell one item by name, or turn on auto-sell and it sells everything on your list whenever a shop is open.

**Version:** 2.1.3 · **Author:** Ivaar, modified by Linktri

## Features

- **Auto-sell:** watches your inventory and sells the items on your list while an NPC shop is open
- **Saved list:** your list is kept between sessions
- **Ready to use:** comes with a list of common Gr. Velkk Coffer drops
- **Name checking:** warns you about names that don't exist and items NPCs won't buy
- **Shop detection:** pauses when you close the shop and picks up again at the next one
- **Manual selling:** sell one item without touching your list

## Installation

1. Put the `SellNPC` folder in `Windower/addons/`.
2. In game: `//lua load sellnpc`
3. To load it every time, add `lua load sellnpc` to `Windower/scripts/init.txt`.

## Commands

| Command | What it does |
|---|---|
| `//sellnpc <item name>` | Sell that item. If no shop is open, it sells when you open one |
| `//sellnpc auto` (or `start`) | Turn auto-sell on. Starts now if a shop is open, otherwise when you open one |
| `//sellnpc stop` (or `off`) | Stop all selling |
| `//sellnpc status` | Show whether auto-sell is on and whether a shop is open |
| `//sellnpc list` | Show your auto-sell list |
| `//sellnpc add <item name>` | Add an item to the list |
| `//sellnpc remove <item name>` | Remove an item from the list |
| `//sellnpc clear` | Empty the list |
| `//sellnpc reset` | Go back to the default list |
| `//sellnpc help` | Show the commands |

Item names aren't case-sensitive, and auto-translate works.

```
//sellnpc Hare Meat
//sellnpc add Rabbit Hide
//sellnpc remove Bird Egg
```

## How auto-sell works

1. Open an NPC shop.
2. Run `//sellnpc auto`.
3. It sells everything in your inventory that's on your list, then watches for more.
4. It pauses when you close the shop or zone, and resumes at the next shop until you run `//sellnpc stop`.

## Default list

Acheron Shield, Beehive Chip, Bird Egg, Chapuli Wing, Chapuli Horn, Colibri Beak, Colibri Feathers, Crab Shell, Craklaw Pincer, Flytrap Leaf, Giant Stinger, Hare Meat, High-Quality Crab Shell, Honey, Matamata Shell, Land Crab Meat, Prize Powder, Raaz Hide, Raaz Tusk, Rabbit Hide, Raptor Skin, Snap. Secretion, Snap. Tendril, Tulfaire Feather, Velkk Mask, Velkk Necklace, Voay Sword -1, Voay Staff -1

`//sellnpc reset` brings this list back at any time.

## Settings

Your list is saved for each character in `data/settings.xml` as soon as you change it.

## Good to know

- SellNPC can't open a shop for you.
- Items NPCs won't buy are skipped with a warning.
- If an NPC refuses an item 5 times in a row, it's skipped until you open a shop again.
