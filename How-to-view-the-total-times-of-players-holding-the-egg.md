# How to create a scoreboard to view the total times of players holding the egg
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