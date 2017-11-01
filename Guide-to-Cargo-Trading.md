By buying cargo crates for cheap in one system and selling them at another, you can make good amounts of profit. You get cargo crates from vendor booths at eco stations. It is recommended that you already have a cargo ship with auto loading and perhaps auto unloading, several double chests (at least two is recommend), and a hyperdrive.

To load cargo crates in your ship, you should hook it up to a booth with a docking tube and loading pipe. For an example of auto loading systems, see the spawn cargo (colonist) ships from tier 2+ (starting with the heavy shuttle).

Cargo crates are cheap in import systems and sell for more in export systems.

|            | Exporting System | Importing System | Content                                                        | Price per Crate | Selling Price | Profit per Crate | Profit per Chest |
|------------|:----------------:|:----------------:|----------------------------------------------------------------|:---------------:|:-------------:|:----------------:|:----------------:|
|    Wood    |      Sobrii      |       Ignum      | Acacia Wood, Oak Wood, Oak Wood Planks, Stick                  |          20.0 c |        24.0 c |            4.0 c |          108.0 c |
| Foodstuffs |      Sobrii      |   Ignum, Frigus  | Raw Fish, Raw Chicken, Apple,  Bread, Carrot, Beetroot, Potato |          10.0 c |        12.5 c |            2.5 c |           67.5 c |
|  Minerals  |      Frigus      |      Sobrii      | Coal, Iron Ingot, Gold Ingot                                   |          50.0 c |        55.0 c |            5.0 c |          135.0 c |
|     Ice    |      Frigus      |       Ignum      | Snow, Snowball, Ice, Packed Ice                                |           5.0 c |         7.0 c |            2.0 c |           54.0 c |
|   Nether   |       Ignum      |      Frigus      | Soulsand, Netherrack                                           |          15.0 c |        17.0 c |            2.0 c |           54.0 c |







Foodstuffs:
  importSystems:
  - ignum
  exportSystems:
  - sobrii
  products:
  - BREAD
  - APPLE
  - RAW_FISH
  - RAW_CHICKEN
  - POTATO_ITEM
  - BEETROOT
  - CARROT_ITEM
  color: GREEN
  exportPrice: 10.00
  importPrice: 12.00
Wood:
  importSystems:
  - ignum
  exportSystems:
  - sobrii
  products:
  - WOOD
  - LOG
  - LOG_2
  - STICK
  color: BROWN
  exportPrice: 20.00
  importPrice: 23.50
Ice:
  importSystems:
  - ignum
  exportSystems:
  - frigus
  products:
  - ICE
  - PACKED_ICE
  - SNOW_BALL
  - SNOW_BLOCK
  color: WHITE
  exportPrice: 5.00
  importPrice: 6.00
Nether:
  importSystems:
  - frigus
  exportSystems:
  - ignum
  products:
  - NETHERRACK
  - SOUL_SAND
  - GLOWSTONE_DUST
  color: RED
  exportPrice: 15.00
  importPrice: 17.50
Minerals:
  importSystems:
  - sobrii
  exportSystems:
  - frigus
  products:
  - COAL
  - IRON_INGOT
  - GOLD_INGOT
  - EMERALD
  - DIAMOND
  color: GRAY
  exportPrice: 50
  importPrice: 53