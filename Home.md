# Before Starting  
Yes, CFW is needed to export data from RAM or savedata.

# Inputs  
- Your `main` savedata can be exported using any save manager. This is used to obtain accurate shiny rolls from Pokédex completion and Shiny Charm. Update this save file if you complete more Pokédex entries.
- Your MMO block can be added in several ways. This must be from while you are in Jubilife Village.
    - If you are exporting your `main` savedata each time, the program will fetch the save block from the save file if no `mmo.bin` exists.
    - It is also possible to read the MMO block separately. Export block key `7799EB86` and name this `mmo.bin`.
        ![image](https://user-images.githubusercontent.com/30205550/158843984-6313fdb5-9e80-4790-8d76-f88d4f4b5e5c.png)  
    - Dumping from RAM is not covered here. 

- Place your `main` savedata and optional `mmo.bin` in the directory like so.  

    ![image](https://user-images.githubusercontent.com/30205550/158839586-10cc1145-a09a-42e6-84d7-424281983526.png)


# Output  
Example output from PermuteMMO:
```
Permuting all possible paths for Crimson Mirelands.
==========
Spawner 2 at (341.2, 55.7, 371.04) shows Budew
SpawnInfo { BaseCount = 8, BonusCount = 6, BaseTable = 5756283129064532496, BonusTable = 1605450383347094236, Type = MMO }
* A2|A2|SB|A1|A1                 >>> Bonus Spawn1 = Roselia (M): 13 *(^ 1) -- NOT ALPHA

Spawner 8 at (577.7, 47.0, 705.23) shows Hippopotas
SpawnInfo { BaseCount = 9, BonusCount = 7, BaseTable = 6787573479037899515, BonusTable = 10955788357789202005, Type = MMO }
* A1|A1|A1|A2|G1|G1|G1|SB|A3     >>> Bonus Spawn3 = α-Hippowdon (F):  1 *(^ 2)
* A3|A2                          >>> Spawn2 = Hippowdon (M):  6 *(^ 9) -- NOT ALPHA
* A4|A1|G1|G2|SB                 >>> Bonus Spawn3 = α-Hippowdon (F):  6 *(^ 2)
* A4|A1|G3|SB|A1|A1|A1           >>> Bonus Spawn1 = α-Hippowdon (M): 15 *(^ 8)

Spawner 10 at (843.5, 76.9, 411.64) shows Petilil
SpawnInfo { BaseCount = 10, BonusCount = 7, BaseTable = 17698717755233340981, BonusTable = 1882770655017490790, Type = MMO }
* A1|A1|A1|A1|A1|A1|G3|SB|A2     >>> Bonus Spawn2 = α-Petilil (F):  1 *(^14)
* A1|A1|A1|A1|A1|A1|G3|SB|A3     >>> Bonus Spawn2 = α-Petilil (F):  1 *(^14)
* A1|A1|A2|A1|A1|G2|SB|A3        >>> Bonus Spawn3 = α-Petilil (F): 10 *(^12)
* A1|A2|A2|A1|G2|G1|SB|A1|A2     >>> Bonus Spawn2 = α-Petilil (F):  8 *(^ 5)
* A1|A3|A2|SB                    >>> Bonus Spawn2 = α-Petilil (F): 10 *(^ 8)
* A1|A4|A1|G1|G2|SB|A3           >>> Bonus Spawn3 = α-Petilil (F):  2 *(^ 9)
* A2|A1|A1|A2|G1|SB|A1           >>> Bonus Spawn1 = α-Petilil (F):  3 *(^ 8)
* A2|A1|A1|A2|G1|SB|A2           >>> Bonus Spawn1 = α-Petilil (F):  3 *(^ 8)
* A2|A1|A1|A2|G1|SB|A3           >>> Bonus Spawn1 = α-Petilil (F):  3 *(^ 8)
* A2|A2|A2|G1|G1|G1|SB           >>> Bonus Spawn1 = α-Petilil (F):  8 *(^ 3)
* A2|A3|A1|G3|SB|A2              >>> Bonus Spawn2 = α-Petilil (F): 11 *(^ 2)
* A2|A3|A1|G3|SB|A3              >>> Bonus Spawn2 = α-Petilil (F): 11 *(^ 2)
* A3|A2|A1|G2|SB|A1|A1           >>> Bonus Spawn1 = α-Petilil (F):  6 ■(^ 0)
* A3|A2|A1|G2|SB|A1|A2           >>> Bonus Spawn1 = α-Petilil (F):  6 ■(^ 0)
* A3|A2|A1|G2|G1|SB              >>> Bonus Spawn3 = α-Petilil (F): 13 *(^12)
* A3|A3|G1|G2|SB                 >>> Bonus Spawn1 = α-Petilil (F):  4 *(^11)
* A4|A2|G2|SB|A1|A2              >>> Bonus Spawn2 = α-Petilil (F): 16 *(^ 4)

Spawner 11 at (765.3, 85.8, 177.86) shows Ursaring
SpawnInfo { BaseCount = 8, BonusCount = 7, BaseTable = 12473008565705293290, BonusTable = 16763660661303439096, Type = MMO }
* A1|A1|A2|G3|SB                 >>> Bonus Spawn2 = α-Ursaluna (M):  2 *(^ 2)
* A1|A2|A1|G3|SB                 >>> Bonus Spawn4 = α-Ursaluna (M):  5 *(^ 5)
* A3|A1|SB|A1|A2                 >>> Bonus Spawn2 = α-Ursaluna (F): 15 *(^ 3)

Done permuting area.
```  

- The coordinates `(341.2, 55.7, 371.04)` are in `(x, y, z)` format. Look at the first and last coordinate values; `y` is the distance off the ground and is not represented on a 2D map. Each map is 1280 x 1280 in the (x, z) directions, and `(0, 0)` is the top left of the map.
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
    - `α-Petilil (F):  6 ■(^ 0)` denotes that this is a shiny female Petilil that required 17 shiny rolls and the final Pokémon will have a xor value of 0 (appears as square shiny in games that allow it).