# Starship Production
Starship Production begins with a design for a ship. This can be made in a singleplayer world, a build server, or even in survival on the server itself. Then, people usually copy it over to survival using a mod called schematica. You can also hand-build it. After you have built your perfect ship, you can then save it using <b>blueprints</b>. Blueprints are files that get stored and let you save a copy of your starship so that you can rebuild it even if your original copy gets destroyed! You can also use this functionality to make mass-producing factories.

# The _/blueprint_ Command
To manage blueprints, you use `/blueprint`. To save or create a blueprint, you must first be piloting a ship. Then, come up with a name for it. Then, do `/blueprint save <name>`. Now you can do `/blueprint list` to see your blueprints, or you can do `/blueprint info <name>` to see a detailed list of what materials are required to build it. If you would like to remove your blueprint, do `/blueprint delete <name>`.

# Starship Factories 
Starship Factories are what make blueprints truly useful - you can use them to easily replicate any blueprint you have saved!

To make one, you must create the starship factory multiblock (as shown below). For the sign, put `[shipfactory]` on the first line and the name of the blueprint on the second line. <i>Note: You can only use blueprints that belong to you. If someone else has a blueprint with the same name, it won't work for you when you create the sign</i>. It should then create the factory sign. You need a focusing lens in the fuel and smelting slot, as with base shields.

Multiblock:

![](https://cdn.discordapp.com/attachments/268890047153963011/336347482797637633/unknown.png)

Once you have it set up, you must make sure you have all of the required materials in the chest. Also make sure that there is a clear space to the front right of the back of the factory. Finally, you can right click the sign and watch it build your ship automatically!

UPDATE: You can now use ship factories with money instead of items - simply put a gold nugget/ingot/block in the fuel slot, and it will  use credits instead. To see the cost do `/blueprint info <blueprint>` and it will tell you before the block distribution.