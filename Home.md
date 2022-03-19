# Before Starting  
Yes, CFW is needed to export data from RAM or savedata.

# Inputs  
- Your `main` savedata can be exported using any save manager. This is used to obtain accurate shiny rolls from Pokédex completion and Shiny Charm. Update this save file if you complete more Pokédex entries.
- Your MMO block can be added in several ways.
    - If you are exporting your `main` savedata each time, the program will fetch the save block from the save file if no `mmo.bin` exists.
    - It is also possible to read the MMO block separately. Export block key `7799EB86` and name this `mmo.bin`.
        ![image](https://user-images.githubusercontent.com/30205550/158843984-6313fdb5-9e80-4790-8d76-f88d4f4b5e5c.png)  
    - Dumping from RAM is not covered here. 

- Place your `main` savedata and optional `mmo.bin` in the directory like so.  

    ![image](https://user-images.githubusercontent.com/30205550/158839586-10cc1145-a09a-42e6-84d7-424281983526.png)


# Output  
Example output from PermuteMMO:
```
==========
Permuting all possible paths for Crimson Mirelands.
==========
Spawner 1 at (341.2, 55.7, 371.04) shows Onix
SpawnInfo { BaseCount = 9, BonusCount = 6, BaseTable = 7728816322758267991, BonusTable = 5067301193401662848 }
* A1|A1|A1|A1|A1|G2|SB|A2        >>> Bonus Spawn2 = α-Onix:  2 *(^15)
* A1|A2|A1|A1|G1|G1|SB|A1        >>> Bonus Spawn1 = α-Onix:  1 *(^12)
* A1|A2|A1|A1|G1|G1|SB|A2        >>> Bonus Spawn1 = α-Onix:  1 *(^12)
* A2|A2|A1|G1|G1|SB|A1           >>> Bonus Spawn1 = α-Onix: 12 *(^15)
* A2|A2|A1|G1|G1|SB|A2           >>> Bonus Spawn1 = α-Onix: 12 *(^15)
* A3|A2|G1|G1|SB                 >>> Bonus Spawn4 = α-Onix: 13 *(^ 6)
* A3|A2|G1|G1|SB|A2              >>> Bonus Spawn2 = α-Onix: 13 *(^ 3)
* A4|A1|G2|SB                    >>> Bonus Spawn2 = α-Onix:  6 *(^11)

Spawner 4 at (580.0, 38.3, 902.2) shows Gastly
SpawnInfo { BaseCount = 10, BonusCount = 6, BaseTable = 2500828034428872563, BonusTable = 5162342064273849495 }
* A1|A1|A1|A3|G1|G1|G1|SB        >>> Bonus Spawn2 = Haunter:  5 *(^14) -- NOT ALPHA
* A1|A1|A2|A1|A1|G2|G1|SB        >>> Bonus Spawn4 = Haunter:  5 *(^11) -- NOT ALPHA
* A1|A4|A1|G2|SB|A1|A1           >>> Bonus Spawn1 = Haunter: 14 ■(^ 0) -- NOT ALPHA
* A2|A1|A1|A2|G2|G1|SB           >>> Bonus Spawn3 = Haunter:  1 *(^ 3) -- NOT ALPHA
* A2|A1|A2|A1|G3|SB|A1|A1        >>> Bonus Spawn1 = Haunter: 15 *(^11) -- NOT ALPHA
* A2|A1|A3|G1|SB                 >>> Bonus Spawn1 = Haunter: 13 *(^11) -- NOT ALPHA
* A2|A2|A1|A1|G2|G1|SB           >>> Bonus Spawn4 = Haunter:  7 *(^ 4) -- NOT ALPHA
* A2|A2|A2|G1|G2|SB|A2           >>> Bonus Spawn2 = Haunter:  6 *(^ 7) -- NOT ALPHA
* A3|A1|A1|A1|G1|G2|SB           >>> Bonus Spawn4 = Haunter: 17 ■(^ 0) -- NOT ALPHA
* A3|A3|G1|G2|SB                 >>> Bonus Spawn2 = Haunter:  5 *(^ 3) -- NOT ALPHA
```  

- The coordinates `(341.2, 55.7, 371.04)` are in `(x, z, y)` format. Each map is 1280 x 1280, and `(0, 0, 0)` is the top left of the map.
- SpawnInfo shows the size of the outbreak as well as which encounter tables it draws from.
- Following the paths requires at least a basic understanding of how MMO permutation RNG works.
    - `A` is for advances. `A1` means to clear 1 Pokémon. `A2` means to clear 2 Pokémon at once.
        - For multiple advances, it is suggested to engage Pokémon in battle and either defeat or capture multiple before leaving the battle.
        - Please note that timid species such as Starly cannot be multi-battled; many others can be multi-battled if stunned with items prior to sending out your Pokémon.
    - `G` is for ghost spawns. `G2` in this case means to remove 2 spawns in any way (when the first wave is down to the last 4 spawns, multi-battling no longer matters), leave, and return.
        - This refers to the mechanic where if the first wave of the outbreak has fewer than 4 Pokémon remaining, leaving the area and returning advances the seed for ghost spawns that are not populated in game.
        - You can set a flag marker and travel at least 120 meters away. You can also fast travel to a nearby camp that is farther than that just to be sure.
    - `SB` is for start bonus. Clear everything remaining in the first wave in any way desired to start the bonus wave.
    - `Bonus Spawn3` in this case means that when the bonus wave spawns the first 4 Pokémon, the 3rd one is expected to be shiny.
    - `Haunter: 17 ■(^ 0)` denotes that this shiny required 17 shiny rolls and the final Pokémon will have a xor value of 0 (appears as square shiny in games that allow it).