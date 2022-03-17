# Before Starting  
Yes, CFW is needed to export data from RAM or savedata.

# Inputs  
- Your `main` savedata can be exported using any save manager. This is used to obtain accurate shiny rolls from Pokédex completion and Shiny Charm. Update this save file if you complete more Pokédex entries.
- Your MMO block can be exported from RAM or the savedata. From the savedata, it is block key `7799EB86`. Dumping from RAM is not covered here. Name this `mmo.bin`.
   
    ![image](https://user-images.githubusercontent.com/30205550/158843984-6313fdb5-9e80-4790-8d76-f88d4f4b5e5c.png)

- Place both of these in the directory like so.  

    ![image](https://user-images.githubusercontent.com/30205550/158839586-10cc1145-a09a-42e6-84d7-424281983526.png)


# Output  
Example output from PermuteMMO:
```
Spawner 6 at (594.0, 145.2, 447.95) shows Stunky
Parameters: SpawnInfo { BaseCount = 9, BonusCount = 6, BaseTable = 5879838338794835955, BonusTable = 8541352368639812887 }
Shiny: A1|A1|A1|A1|A1|G2|SB|A2 >>> Bonus Spawn2 = Skuntank: 15 (^6) -- NOT ALPHA
Shiny: A2|A1|A1|A1|G1|G2|SB >>> Bonus Spawn3 = Skuntank: 11 (^14) -- NOT ALPHA
Shiny: A2|A1|A1|A1|G2|G1|SB|A1|A1 >>> Bonus Spawn1 = Skuntank: 10 (^2) -- NOT ALPHA

Spawner 7 at (451.9, 107.5, 628.09) shows Voltorb
Parameters: SpawnInfo { BaseCount = 8, BonusCount = 6, BaseTable = 8428926536251210133, BonusTable = 11059864247233322566 }
Shiny: A1|A1|A2|G2|G1|SB|A1|A1 >>> Bonus Spawn1 = α-Voltorb-1: 7 (^5)
Shiny: A1|A2|A1|G1|SB|A2 >>> Bonus Spawn2 = α-Voltorb-1: 13 (^15)
Shiny: A1|A3|G1|G2|SB|A2 >>> Bonus Spawn2 = α-Voltorb-1: 2 (^3)
```  

- The coordinates `(594.0, 145.2, 447.95)` are in `(x, z, y)` format. Each map is 1280 x 1280, and `(0, 0, 0)` is the top left of the map.
- Parameters show the size of the outbreak as well as which encounter tables it draws from.
- Following the paths requires at least a basic understanding of how MMO permutation RNG works.
    - `A` is for advances. `A1` means to clear 1 Pokémon. `A2` means to clear 2 Pokémon at once.
        - For multiple advances, it is suggested to engage Pokémon in battle and either defeat or capture multiple before leaving the battle.
        - Please note that timid species such as Starly cannot be multi-battled; many others can be multi-battled if stunned with items prior to sending out your Pokémon.
    - `G` is for ghost spawns. `G2` in this case means to remove 2 spawns in any way (when the first wave is down to the last 4 spawns, multi-battling no longer matters), leave, and return.
        - This refers to the mechanic where if the first wave of the outbreak has fewer than 4 Pokémon remaining, leaving the area and returning advances the seed for ghost spawns that are not populated in game.
        - If you are flying, you can set a flag marker and travel at least 120 meters away. You can also fast travel to a nearby camp that is farther than that just to be sure.
    - `SB` is for start bonus. Clear everything remaining in the first wave in any way desired to start the bonus wave.
    - `Bonus Spawn3` in this case means that when the bonus wave spawns the first 4 Pokémon, the 3rd one is expected to be shiny.
    - `α-Voltorb-1: 2 (^3)` denotes that this shiny required 2 shiny rolls and the final Pokémon will have a xor value of 3.