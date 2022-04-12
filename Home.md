# Before Starting  
Yes, CFW is needed to export data from RAM or savedata.

# Inputs  
- Your `main` savedata can be exported using any save manager. This is used to obtain accurate shiny rolls from Pokédex completion and Shiny Charm. Update this save file if you complete more Pokédex entries.
- Your MMO and MO block can be added in several ways. This must be from while you are in Jubilife Village.
    - If you are exporting your `main` savedata each time, the program will fetch the save block from the save file if no `mmo.bin` or `mo.bin` exists.
    - It is also possible to read these MMO blocks separately. Export block key `7799EB86` and name this `mmo.bin`. Export block key `1E0F1BA3` and name this `mo.bin`.  
        ![image](https://user-images.githubusercontent.com/30205550/158843984-6313fdb5-9e80-4790-8d76-f88d4f4b5e5c.png)  

    - Your MO block and MMO block can be exported as a combined file named `combo.bin`. This should include the `0x190` bytes of the MO block immediately followed by the `0x3980` bytes of the MMO block. This is only available if dumped from RAM, which is not covered here.

- Place your `main` savedata and optional `mmo.bin`/`mo.bin` or `combo.bin` in the directory like so.  

    ![image](https://user-images.githubusercontent.com/30205550/158839586-10cc1145-a09a-42e6-84d7-424281983526.png)

- It is possible to have the program check a single spawner by adding a file named `spawner.json` into the directory. It should be formatted thusly:  
    ```
    {
      "Seed": "16045686375800883966",
      "Species": 393,
      "BaseCount": 10,
      "BaseTable": "0xD50704A9B3BC059C",
      "BonusCount": 7,
      "BonusTable": "0x4D93B808270B420B"
    }
    ```
    - For MMOs, find the encounter table hashes in [Encounters_NHO.txt](https://gist.github.com/Lusamine/eaf012b35bfde9c15905c811d5d8fb5a) and fill it in for the BaseTable and BonusTable.
    - Leave BonusTable as 0 for no bonus table.
    - Leave both BaseTable and BonusTable as 0 to simulate a regular MO.


- The program first checks for the presence of the `spawner.json` file, then `combo.bin` file, then the `mmo.bin` and `mo.bin` files, then pulls from the save file.

# Interpreting Output  
Example output from PermuteMMO:
```
Spawner 13 at (590.5, 106.7, 119.12) shows Haunter
Parameters: SpawnInfo { BaseCount = 9, BonusCount = 7, BaseTable = 11640619899490498409, BonusTable = 18187875323045226623, Type = MMO, HasBase = True, HasBonus = True }
Seed: 5562585679094010232
```  
- The coordinates are in `(x, y, z)` format. Look at the first and last coordinate values; `y` is the distance off the ground and is not represented on a 2D map. Each map is 1024 x 1024 in the (x, z) directions, and `(0, 0)` is the top left of the map.
- SpawnInfo shows the size of the outbreak as well as which encounter tables it draws from.


```
* A1|A1|A1|A2                           >>>       Spawn2 = α-Gengar (F): 17 * 09/31/17/26/31/31 Naive
* -> -> -> -> G1|G1|CR|A4               >>> Bonus Spawn4 = α-Gengar (F):  4 ■ 31/02/01/31/31/31 Rash    ~~ Chain result!
```   

Following the paths requires at least a basic understanding of how MMO permutation RNG works.
- `A` is for advances. `A1` means to clear 1 Pokémon. `A2` means to clear 2 Pokémon at once.
    - For multiple advances, it is suggested to engage Pokémon in battle and either defeat or capture multiple before leaving the battle.
    - Timid species such as Starly cannot be multi-battled with each other, but they can be pulled into battle with aggressive Pokémon.  Some conditionally-aggressive Pokémon can be multi-battled if stunned with items prior to sending out your Pokémon.
- `S` is for scaring timid Pokémon and then fast traveling to a camp. When a timid Pokémon is scared, a red "!" will appear above its head and then it will run away. You will need to fast travel right as they are running away. Here are [two examples](https://imgur.com/a/Pthp6mD).
- `G` is for ghost spawns. `G2` in this case means to remove 2 spawns in any way (when the first wave is down to the last 4 spawns, multi-battling no longer matters), leave, and return.
    - This refers to the mechanic where if the first wave of the outbreak has fewer than 4 Pokémon remaining, leaving the area and returning advances the seed for ghost spawns that are not populated in game.
    - You can set a flag marker and travel at least 120 meters away. You can also fast travel to a nearby camp that is farther than that just to be sure.
- `CR` is for "clear remaining". Clear everything remaining in the first wave in any way desired to start the bonus wave.
- `Bonus Spawn3` means that when the bonus wave spawns the first 4 Pokémon, the 3rd one is expected to be shiny.
- `α-Gengar (F):  4 ■` denotes that this is a shiny alpha Gengar that required 4 shiny rolls and the final Pokémon will be a square shiny in games with star/square differentiation. A `*` means it will appear as star shiny instead. LA has only one shiny type so this is not visible.
- `Chain result!` indicates a path that will yield multiple results if traversed. In this case, the `A1|A1|A1|A2` will yield a shiny alpha Gengar, and then continuing the path with `G1|G1|CR|A4` will yield a second shiny alpha Gengar.

```
* A1|A2|A2|A3|A3                        >>>       Spawn1 =   Tangela (M):  6 * 30/03/31/21/18/10 Hasty   -- NOT ALPHA ~~ Spawns multiple results!
* A1|A2|A2|A3|A3                        >>>       Spawn3 =   Tangela (M):  6 * 07/03/19/01/10/16 Gentle  -- NOT ALPHA ~~ Spawns multiple results!
* A1|A2|A2|A3|A4                        >>>       Spawn1 =   Tangela (M):  6 * 30/03/31/21/18/10 Hasty   -- NOT ALPHA ~~ Spawns multiple results!
* A1|A2|A2|A3|A4                        >>>       Spawn3 =   Tangela (M):  6 * 07/03/19/01/10/16 Gentle  -- NOT ALPHA ~~ Spawns multiple results!
```  
- Any path marked as `Spawns multiple results!` will spawn multiple shiny Pokémon in a single batch.


```
* A1|A1|A1|A2|A1|G1|G1|CR|A1|A4         >>> Bonus Spawn4 =   Ambipom (M):  7 * 30/31/31/31/22/07 Hardy   -- NOT ALPHA -- Skittish: Aggressive!
* A1|A1|A1|S2|A1|G1|G1|CR|A1|A4         >>> Bonus Spawn4 =   Ambipom (M):  7 * 30/31/31/31/22/07 Hardy   -- NOT ALPHA -- Skittish: Multi scaring!
* A1|A1|A2|A1|A1                        >>>       Spawn1 =   Aipom (M): 17 * 04/14/11/13/02/14 Quiet   -- NOT ALPHA -- Skittish: Aggressive!
* A1|A1|S2|A1|A1                        >>>       Spawn1 =   Aipom (M): 17 * 04/14/11/13/02/14 Quiet   -- NOT ALPHA -- Skittish: Multi scaring!
* A1|A2|A1|A1|A1|G3|CR|A1|A4            >>> Bonus Spawn4 =   Ambipom (M): 11 * 20/27/31/27/31/31 Bold    -- NOT ALPHA -- Skittish: Aggressive!
* A1|S2|A1|A1|A1|G3|CR|A1|A4            >>> Bonus Spawn4 =   Ambipom (M): 11 * 20/27/31/27/31/31 Bold    -- NOT ALPHA -- Skittish: Multi scaring!
* S3|A1|A1|A1|G1|G1|G1|CR               >>> Bonus Spawn3 =   Ambipom (F): 10 * 31/31/31/24/13/17 Impish  -- NOT ALPHA -- Skittish: Multi scaring!
* S3|A1|A1|A2|G1|CR                     >>> Bonus Spawn1 =   Ambipom (F):  8 * 13/17/23/31/31/31 Jolly   -- NOT ALPHA -- Skittish: Multi scaring with aggressive!
* S3|A1|A1|S2|G1|CR                     >>> Bonus Spawn1 =   Ambipom (F):  8 * 13/17/23/31/31/31 Jolly   -- NOT ALPHA -- Skittish: Multi scaring!
```  
- `Skittish` refers to a Pokémon that will run away when frightened and cannot be multibattled with other skittish Pokémon.
    - `Skittish: Aggressive!` means that this path has enough aggressive species (e.g. evolved species or alpha species) to allow for multibattling. Any number of aggressive species can be multibattled with one skittish Pokémon by throwing items at the skittish Pokémon, attracting the attention of the aggressive Pokémon, and sending out your own Pokémon.
    - `Skittish: Single advances!` means that this path can be traversed by catching all the skittish Pokémon one by one.
    - `Skittish: Multi scaring!` means that this path can be traversed by scaring off a certain number of skittish Pokémon.
    - `Skittish: Multi scaring with aggressive!` means that this path is predominantly skittish and can be traversed with a combination of scaring and multi-battling with aggressive Pokémon.
- `Single advances!` by itself means this is a path that can be traversed by catching all the Pokémon one by one.