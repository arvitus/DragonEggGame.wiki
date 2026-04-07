Since version `2.0` you can specify `Actions` that are triggered on certain [events](#triggers) and executed if the
condition is met.

Originally designed as a way to add rewards, `Actions` evolved into a flexible and powerful event-based system that lets
you add basically any functionality you want, however you want it. `Actions` allow you to do anything from
sending announcements to giving rewards (e.g. effects) for having the egg. They will even let you give better rewards
based on the time a player holds the egg.

Currently, an `Action` is a Minecraft command that is executed by the server, if a condition is met. You can use any
valid Minecraft command, including commands added by other mods.

> [!IMPORTANT]
> `Actions` are **only** available in version `2.0` and later.

# Structure

Structure of an `Action` object:
```hocon
{
  "trigger": "<trigger>", // the trigger that activates this Action (required at top level, otherwise ignored)
  "condition": "<expression>", // the condition that must be met (<expression> != 0) for the Action to run (optional)
  "actions": [ // a list of Actions to execute (optional)
    "<command>", // shorthand for an Action with only a command,
    <Action2>, // an Action object
    ...
  ],
  "command": "<command>" // a minecraft command to execute (optional)
  // you can use any valid Minecraft command here, including commands added by other mods
}
```

# Triggers

Triggers define when an `Action` is called.

| Name                 | It is called ...                                                            | Additional [Command Placeholders](#command-placeholders) | Version Added |
|----------------------|-----------------------------------------------------------------------------|----------------------------------------------------------|:-------------:|
| `deg:block`          | when the egg is placed as a block.                                          |                                                          |     `2.0`     |
| `deg:item`           | when the egg becomes an item (e.g. is dropped).                             |                                                          |     `2.0`     |
| `deg:inventory`      | when the egg is placed in a block inventory (e.g. chest).                   |                                                          |     `2.0`     |
| `deg:entity`         | when the egg is placed in an entity inventory (e.g. item frame, chest boat) |                                                          |     `2.0`     |
| `deg:player`         | when the egg enters a players inventory.                                    |                                                          |     `2.0`     |
| `deg:falling_block`  | when the egg becomes a falling block entity.                                |                                                          |     `2.0`     |
| `deg:second`         | every second.                                                               |                                                          |     `2.0`     |
| `deg:bearer_changed` | after the bearer changed, e.g. someone stole the egg.                       | `old_bearer`, `old_bearer_id`                            |     `2.3`     |

> [!NOTE] 
> All entities (items, falling blocks, players, etc.) will trigger multiple times if they move while holding
the egg.

# Command Placeholders

Command placeholders are available in `Action` commands and use the format `{{<placeholder>}}`, where `<placeholder>` must be
replaced with the placeholder name.

| Name             | Description                                                                       |
|------------------|-----------------------------------------------------------------------------------|
| `bearer`         | The name of the bearer.                                                           |
| `bearer_id`      | The UUID of the bearer.                                                           |
| `nearby`         | Shortcut for `@a[predicate=deg:is_nearby]` (see [predicates](./home#predicates)). |

> [!NOTE]
> You cannot use regular [placeholders](./home#placeholders) here and vice versa!

# Expressions

Expressions are a way to calculate a value based on various [variables](#variables) related to the egg's
state. Expression variables are numbers and expressions also return a number. If used as a [condition](#structure), the
expression is considered `true` if the result is not equal to `0`.

Additionally, you can use `${<expression>}` in `Action` commands, where `<expression>` must be replaced with a valid
expression. The result of the expression will then be inserted in place of the placeholder.

> [!IMPORTANT] 
> Make sure the result is a type that is compatible with the type expected by the command!
For example, most commands expect integer values, so make sure the calculation results in an integer in those cases.
The [functions](#functions) `round(a, b)`, `floor(a)`, and `ceil(a)` can help with that.

> [!TIP]
> If the result of an expression is a full number, it will be converted to an integer automatically. E.g. `round(3.0214, 1) + 2.0` -> `5`. Although, because of [floating-point errors](https://en.wikipedia.org/wiki/Floating-point_arithmetic#Accuracy_problems) it is advised to always convert to an integer explicitly, if one is required.

For information on default functions and operators, see: https://www.objecthunter.net/exp4j/

## Variables

| Name               | Type     | Description                                                                                                   |
|--------------------|----------|---------------------------------------------------------------------------------------------------------------|
| `bearerTime`       | `int`    | The time in seconds since the last bearer change.                                                             |
| `blockTime`        | `int`    | The time in seconds since the egg was last placed.                                                            |
| `totalBlockTime`   | `int`    | The total time in seconds the egg has been placed, since the last bearer change.                              |
| `playerTime`       | `int`    | The time in seconds since the egg has last entered the bearers inventory.                                     |
| `totalPlayerTime`  | `int`    | The total time in seconds the egg has been in the bearers inventory, since the last bearer change.            |
| `itemTime`         | `int`    | The time in seconds since the egg became an item entity.                                                      |
| `totalItemTime`    | `int`    | The total time in seconds the egg has been an item entity, since the last bearer change.                      |
| `entityTime`       | `int`    | The time in seconds since the egg was last placed in an entity inventory (not player).                        |
| `totalEntityTime`  | `int`    | The total time in seconds the egg has been in an entity inventory (not player), since the last bearer change. |
| `invTime`          | `int`    | The time in seconds since the egg was last placed in a block inventory.                                       |
| `totalInvTime`     | `int`    | The total time in seconds the egg has been in a block inventory, since the last bearer change.                |
| `fallingTime`      | `int`    | The time in seconds since the egg became a falling block entity.                                              |
| `totalFallingTime` | `int`    | The total time in seconds the egg has been a falling block entity, since the last bearer change.              |
| `x`                | `double` | The X coordinate of the egg, at the center of the block.                                                      |
| `y`                | `double` | The Y coordinate of the egg, at the center of the block.                                                      |
| `z`                | `double` | The Z coordinate of the egg, at the center of the block.                                                      |
| `randX`            | `int`    | The randomized X block coordinate of the egg.                                                                 |
| `randY`            | `int`    | The randomized Y block coordinate of the egg.                                                                 |
| `randZ`            | `int`    | The randomized Z block coordinate of the egg.                                                                 |

## Functions

For a list of default functions, look [here](https://www.objecthunter.net/exp4j/#Built-in_functions).

| Signature                 | Description                                                            | Example                       |
|---------------------------|------------------------------------------------------------------------|-------------------------------|
| `rnd(a)` -> `double`      | Returns a pseudo random number between `0` and `a` (`0 <= rnd(a) < a`) | `rnd(1)` -> `0.812`           |
| `min(a, b)` -> `double`   | Returns the smaller of `a` and `b`                                     | `min(5, 8)` -> `5.0`          |
| `max(a, b)` -> `double`   | Returns the larger of `a` and `b`                                      | `max(5, 8)` -> `8.0`          |
| `round(a, b)` -> `double` | Rounds `a` to `b` decimal places                                       | `round(3.14159, 2)` -> `3.14` |

## Operators

For a list of default operators, look [here](https://www.objecthunter.net/exp4j/).

| Operator | Name                  | Returns                                            | Example           |
|----------|-----------------------|----------------------------------------------------|-------------------|
| `==`     | Equals                | `1` if true and `0` otherwise                      | `1 == 1.0` -> `1` |
| `!=`     | Not equals            | `1` if true and `0` otherwise                      | `1 != 1.0` -> `0` |
| `<`      | Less than             | `1` if true and `0` otherwise                      | `0 < 1` -> `1`    |
| `>`      | Greater than          | `1` if true and `0` otherwise                      | `1 > 1` -> `0`    |
| `<=`     | Less than or equal    | `1` if true and `0` otherwise                      | `1 <= 1` -> `1`   |
| `>=`     | Greater than or equal | `1` if true and `0` otherwise                      | `0 >= 1` -> `0`   |
| `&&`     | Logical and           | `0` if at least one value is `0` and `1` otherwise | `0 && 1` -> `0`   |
| `\|\|`   | Logical or            | `0` if both values are `0` and `1` otherwise       | `0 \|\| 1` -> `1` |

> [!TIP]
> Operators can be chained together and also used with functions and variables, not just numbers.

# Example

```hocon
actions = [
  {
    "trigger": "deg:block",
    "condition": "blockTime == 0", // <-- only run if it was not already a block
    "actions": [
      "tellraw @a {\"text\":\"The Dragon Egg has been deployed. Go find it!\", \"color\":\"yellow\"}",
      {
        "condition": "totalBlockTime == 0", // <-- only run once when the egg is placed the first time
        "command": "effect give {{bearer_id}} minecraft:strength 300 1"
      } //                            ^-- will insert the uuid of the bearer
    ]
  },
  {
    "trigger": "deg:second",
    "condition": "blockTime == 0 && bearerTime % 30 == 0", // <-- runs every 30 seconds if the egg is not placed
    "actions": [
      {
        "condition": "bearerTime == 0", // <-- When the bearer changed (someone stole the egg)
        "command": "tellraw {{bearer}} {\"text\":\"The Dragon Egg needs to be placed down in the next 10 Minutes!\", \"color\":\"red\"}"
      }, //                     ^-- will insert the name of the bearer
      {
        "condition": "bearerTime == 300", // <-- 5 minutes after the bearer changed
        "command": "tellraw {{bearer}} {\"text\":\"The Dragon Egg needs to be placed down in the next 5 Minutes!\", \"color\":\"red\"}"
      }, //                     ^-- will insert the name of the bearer
      {
        "condition": "bearerTime >= 600", // <-- after 10 minutes and every 30 seconds thereafter
        "actions": [
          "tellraw {{bearer}} {\"text\":\"The Dragon Egg needs to be placed down!\", \"color\":\"red\"}",
          //           ^-- will insert the name of the bearer
          "effect give {{bearer_id}} minecraft:poison 5 ${floor(bearerTime / 400)}",
          //                 ^-- will insert the uuid of the bearer
        ]
      }
    ]
  }
]
```