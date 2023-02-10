
Following APIs are available. They accept any HTTP request method(although they probably shoouldn't)


## `http://localhost:{port}/missions`

List of all mission packs that are currently loaded, or saved in DeMiL setting file(Modsettings/DeMiLService.json).
Please note that all unloaded mods can be loaded through following API even if they are not listed here, as long as they are already downloaded.

### Result
```json
[
  {
    "SteamID": "2324805341",
    "ModID": "tepelsMissions",
    "Title": "tepel's Missions",
    "LoadURL": "http://localhost:8095/loadMission?steamID=2324805341",
    "DetailURL": "http://localhost:8095/missionDetail?steamID=2324805341"
  },...
]
```

## `http://localhost:{port}/missionDetail?steamID={steamID}`

Shows detail of the mission pack, as well as all the available missions.
This also load the mod in game. (This will not refresh the mission binder.)
### Result
```json
{
  "SteamID": "2324805341",
  "ModID": "tepelsMissions",
  "Title": "tepel's Missions",
  "Missions": [{
      "Title": "Grammaphobia",
      "MissionID": "mod_tepelsMissions_mission 1",
      "Description": "Sorry, but I can only read sphenogram. ",
      "FactoryMode": "Static",
      "BombData": [...],
      "BombCount": 1,
      "StartURL": "http://localhost:8095/startMission?steamID=2324805341&missionID=mod_tepelsMissions_mission 1"
  }],
  "LoadURL": "http://localhost:8095/loadMission?steamID=2324805341"
}

```

`BombData` includes information about the bomb(s) that spawns in the mission.

```json
{
    "TimeLimit": 7260.0,
    "NumStrikes": 8,
    "TimeBeforeNeedyActivation": 90,
    "FrontFaceOnly": false,
    "OptionalWidgetCount": 5,
    "ComponentPools": [
        [
            "GSNineBall"
        ],...
    ]
}
```


## `http://localhost:{port}/loadMission?steamID={steamID}`

Loads the mod in game and refresh the mission binder.
### Result
```json
{
  "Loaded mission": "2324805341"
}
```

## `http://localhost:{port}/startMission?&missionID={missionID}`

Start the mission with specified mission ID.

Following query parameters are also accepted.
* `steamID={steamID}` - Load the specified mod before starting the mission. 
* `seed={seed}` - Specify mission seed.
* `force=true` - Start the mission without checking the mission can be run in the current setting.

### Result
```
{
  "MissionID": "mod_tepelsMissions_mission 1",
  "Seed": "-1"
}
```

## `http://localhost:{port}/saveAndDisable`

Save mission pack data to the DeMiL setting file(Modsettings/DeMiLService.json), and disables the mods.
Disabling only happens after the game is rebooted.

### Result
```
{
  "Saved missions": [
    {
      "SteamID": "2324805341",
      "ModID": "tepelsMissions",
      "Title": "tepel's Missions",
      "LoadURL": "http://localhost:8095/loadMission?steamID=2324805341",
      "DetailURL": "http://localhost:8095/missionDetail?steamID=2324805341"
    },...
  ]
}
```



