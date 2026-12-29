# PrecisionSorter

An Oxide plugin for Rust servers. Players choose which items and categories each storage box accepts, then move their loot with one click.

## Features

* A panel next to the open box, with item search and category browsing
* Accept a whole category and exclude single items from it
* Whitelist or blacklist for each box
* Filters are saved for each box and reset on a new map

## Install

1. Copy `src/PrecisionSorter.cs` into the `oxide/plugins` folder of your server.
2. Give players the permissions they need, for example `oxide.grant group default precisionsorter.use`.

## Actions

Use the buttons in the panel, or the chat command with a box open.

| Command | What it does | Permission |
|---|---|---|
| `/ps this` | Moves accepted items from your inventory into the open box | `precisionsorter.use` |
| `/ps nearby` | Sends each item to the best matching box around you | `precisionsorter.nearby` |
| `/ps arrange` | Sorts the box, accepted items first | `precisionsorter.arrange` |
| `/ps dumpall` | Moves your whole inventory into the box | `precisionsorter.dumpall` |
| `/ps lootall` | Moves everything from the box to you | `precisionsorter.lootall` |
| `/ps find <text>` | Finds item names | `precisionsorter.use` |
| `/ps exclude <item>` | Excludes an item from the open box, or allows it again | `precisionsorter.use` |

Every action needs `precisionsorter.use` as well.

## Support

<p align="center">
  <a href="https://buymeacoffee.com/basarersek"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/basarersek/basarersek/main/assets/coffee_still.webp"><source type="image/avif" srcset="https://raw.githubusercontent.com/basarersek/basarersek/main/assets/coffee.avif"><img src="https://raw.githubusercontent.com/basarersek/basarersek/main/assets/coffee_still.webp" width="640" alt="Buy me a coffee. If my work helps you, you can support it at buymeacoffee.com/basarersek."></picture></a>
</p>
