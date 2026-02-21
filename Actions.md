Since version `2.0` you can specify `Actions` that are triggered on certain [events](#triggers) and executed if the
condition is met.

Originally designed as a way to add rewards, `Actions` evolved into a flexible and powerful event-based system that lets
you add basically any functionality you want, however you want it. `Actions` allow you to do anything from
sending announcements to giving rewards (e.g. effects) for having the egg. They will even let you give better rewards
based on the time a player holds the egg.

Currently, an `Action` is a Minecraft command that is executed by the server, if a condition is met. You can use any
valid
Minecraft command, including commands added by other mods.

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

| Name                | It is called ...                                                            |
|---------------------|-----------------------------------------------------------------------------|
| `deg:block`         | when the egg is placed as a block.                                          |
| `deg:item`          | when the egg becomes an item (e.g. is dropped).                             |
| `deg:inventory`     | when the egg is placed in a block inventory (e.g. chest).                   |
| `deg:entity`        | when the egg is placed in an entity inventory (e.g. item frame, chest boat) |
| `deg:player`        | when the egg enters a players inventory.                                    |
| `deg:falling_block` | when the egg becomes a falling block entity.                                |
| `deg:second`        | every second.                                                               |

> [!NOTE] 
> All entities (items, falling blocks, players, etc.) will trigger multiple times if they move while holding
the egg.

# Command Placeholders

Command placeholders are available in `Action` commands and use the format `{{<placeholder>}}`, where `<placeholder>` must be
replaced with the placeholder name.

| Name             | Description                                                                 |
|------------------|-----------------------------------------------------------------------------|
| `bearer`         | The name of the bearer.                                                     |
| `bearer_id`      | The UUID of the bearer.                                                     |
| `nearby`         | Shortcut for `@a[predicate=deg:is_nearby]` (see [predicates](#predicates)). |

> [!NOTE]
> You cannot use regular [placeholders](./home#placeholders) here and vice versa!