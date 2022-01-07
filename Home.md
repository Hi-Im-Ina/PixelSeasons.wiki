# Dependencies
- [Pixelmon](https://reforged.gg/)
- [SereneSeasons](https://www.curseforge.com/minecraft/mc-mods/serene-seasons)

# Installation
- Check if you have both of the required mods installed (see above) while also making sure you're using their 1.12.2 version.
- Drop PixelSeasons in the mods folder.
- Startup your game and you're good to go!

# Configuration
- Enable [Pixelmon external spawn files](https://pixelmonmod.com/wiki/External_JSON_files).
- Customize your different [spawn conditions](https://pixelmonmod.com/wiki/Better_Spawner/Spawn_Condition) to fit your goal.

PixelSeasons adds in 3 spawn conditions: seasons, subSeasons and tropicalSeasons.
You can populate seasons with any valid [Season](https://github.com/Glitchfiend/SereneSeasons/blob/SS-public/src/main/java/sereneseasons/api/season/Season.java#L9), subSeasons with a valid [SubSeason](https://github.com/Glitchfiend/SereneSeasons/blob/SS-public/src/main/java/sereneseasons/api/season/Season.java#L13-L24) and tropicalSeasons with a valid [Tropical Season](https://github.com/Glitchfiend/SereneSeasons/blob/SS-public/src/main/java/sereneseasons/api/season/Season.java#L83-L88).
These options are case insensitive.

Here is an example Entei that can only spawn between the early and mid Summer.
```json
{
  "id": "Entei",
  "spawnInfos": [
    {
      "spec": {
        "name": "Entei",
        "level": 70
      },
      "stringLocationTypes": [
        "Land"
      ],
      "tags": [
        "legendary"
      ],
      "interval": "legendary",
      "typeID": "pokemon",
      "condition": {
        "times": [
          "DAY"
        ],
        "stringBiomes": [
          "mountainous",
          "volcanic_island"
        ],
        "subSeasons": [
          "early_summer",
          "Mid_Summer"
        ]
      },
      "rarity": 3.0
    }
  ]
}
```