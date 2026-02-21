<div align="center">

# Dragon Egg Game Wiki

[![Static Badge](https://img.shields.io/badge/modrinth-00AF5C?logo=modrinth&logoColor=white)](https://modrinth.com/mod/dragonegggame)
[![Static Badge](https://img.shields.io/badge/GitHub-181717?logo=github)](https://github.com/arvitus/DragonEggGame)
[![Static Badge](https://img.shields.io/badge/Discord-5662f6?logo=discord&logoColor=white)](https://discord.gg/xzdbetZVrn)

A Minecraft mod that adds a small, capture the flag-like minigame to your SMP, making use of the otherwise rarely used
Dragon Egg.

</div>

---

## Trivia

On our SMP Server, we never had any use for the Dragon Egg. After we defeat the Ender Dragon, someone would usually just
take the Dragon Egg, put it in their Ender Chest and leave it there until the end of time. This way the Dragon Egg,
which there exists only one of, never had the opportunity to be used for something bigger. So, after seeing something
similar on another SMP, we decided to make a minigame out of it. This way the Dragon Egg would always be in play and
also encourage some player interaction. This mod helped us enforce the rules of the game and made it easier to play.
**Now we want to share it with you!**

## Rules

These are the rules we came up with for our server. Of course, you can change them however you like!

- Whoever is in possession of the dragon egg, has to place it somewhere accessible in their base.
- Everyone else can now try to steal the dragon egg and then has to place it in their own base, and so on.
- Stealing the egg is only allowed if the current bearer is online or has been offline for at least 3 days.
- It is allowed to hide the egg or protect it from getting stolen but one should be able to obtain it without breaking
  blocks or any massive technical knowledge.
- *It's supposed to be fun, so don't take it too seriously!*

## Features

- Automatic and recursive tracking of the Dragon Egg (even in shulker boxes inside chests)
- Dragon Egg cannot be destroyed
- Dragon Egg may teleport to spawn, when trying to destroy it or if it is otherwise lost or too far from a player
- [Commands](#commands) for information about the game, the current bearer and the egg's (approximate) location
- Global message when the egg is stolen
- Extensive [customization options](#default-configs)
    - Per state (e.g. held by player, in chest, etc.) customization of egg visibility
    - All messages can be customized and
      support [placeholders and the QuickText format](https://placeholders.pb4.eu/user/general/)
    - Run [Actions](#actions) based on events (e.g. when the egg placed)
    - Customizable [BlueMap](https://modrinth.com/mod/bluemap) marker
- [BlueMap](https://modrinth.com/mod/bluemap) integration. *Discord integration is also planned in the far future*
- Custom [Placeholders](#placeholders)
- A rudimentary API (ask on [Discord](https://discord.gg/xzdbetZVrn) or look
  on [GitHub](https://github.com/arvitus/DragonEggGame) for usage)
- **IMPORTANT: It breaks when there is more than one Dragon Egg!**

## Guides
[How to view the total times of players holding the egg](./#How-to-view-the-total-times-of-players-holding-the-egg)