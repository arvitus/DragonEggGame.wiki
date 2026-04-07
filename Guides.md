# Available Guides
### [View the total times of players holding the egg](#how-to-create-a-scoreboard-to-view-the-total-times-of-players-holding-the-egg)
### [Adding an alarm when the egg is being stolen](#how-to-add-an-alarm-when-the-egg-is-being-stolen)

---

# How to create a scoreboard to view the total times of players holding the egg
> [!WARNING]
> This uses features that are only available in version `2.0` and above!

> [!NOTE]
> *This is planned to become a native feature of the mod eventually, but for the foreseeable future this is the preferred method.*

> [!IMPORTANT]
> You need to set this up **before** anyone gets the Dragon Egg for the first time. Otherwise, the values will be inaccurate. Setting this up at a later time, will **NOT** account for the already played time.
## Setup
Create scoreboards and conversion values
```mcfunction
scoreboard objectives add deg.seconds dummy

scoreboard objectives add deg.hours dummy
scoreboard players set #seconds_to_hours deg.seconds 3600
```
## [`Action`](https://modrinth.com/mod/dragonegggame#actions)
Add this as an `Action` in the config:
```json
{
  "trigger": "deg:second",
  "condition": "bearerTime > 0",
  "actions": [
    "scoreboard players add {{bearer}} deg.seconds 1",

    "scoreboard players operation {{bearer}} deg.hours = {{bearer}} deg.seconds",
    "scoreboard players operation {{bearer}} deg.hours /= #seconds_to_hours deg.seconds"
  ]
}
```
This will update the scoreboards every second.

# How to add an alarm when the egg is being stolen
> [!WARNING]
> This uses features that are only available in version `2.0` and above!

You can create an [`Action`](https://modrinth.com/mod/dragonegggame#actions) using the `deg:bearer_changed` [trigger](./Actions#triggers), to execute commands when the egg was stolen.

## Notify when the egg is stolen
To play a sound and send a message to the old bearer when the egg is stolen, add this as an [`Action`](https://modrinth.com/mod/dragonegggame#actions) in the config:
```json
{
  "trigger": "deg:bearer_changed",
  "actions": [
    "playsound minecraft:entity.ender_dragon.growl master {{old_bearer}} ~ ~ ~ 1 1",
    "tellraw {{old_bearer}} [{\"selector\":\"{{bearer}}\",\"color\":\"gold\"}{\"text\":\" just stole the Dragon Egg from you!\",\"color\":\"red\"}]"
  ]
}
```

## Notify when someone is trying to steal the egg
You can use this [`Action`](https://modrinth.com/mod/dragonegggame#actions) to notify the current bearer as soon as someone comes close to the Dragon Egg:
```json
{
  "trigger": "deg:second",
  "condition": "blockTime > 0",
  "actions": [
    "tag @a[tag=deg.nearby,predicate=!deg:is_nearby] remove deg.nearby.announced",
    "tag @a[tag=deg.nearby,predicate=!deg:is_nearby] remove deg.nearby",
    "tag {{nearby}} add deg.nearby",
    
    "execute as @a[tag=deg.nearby,tag=!deg.nearby.announced] run tellraw {{bearer}} [{\"selector\":\"@s\",\"color\":\"gold\"}{\"text\":\" may be trying to steal the Dragon Egg!\",\"color\":\"yellow\"}]",
    "tag @a[tag=deg.nearby,tag=!deg.nearby.announced] add deg.nearby.announced"
  ]
}
```
*How close `nearby` is, can be configured using the `nearby-range` [config option](./Config#config-options).*