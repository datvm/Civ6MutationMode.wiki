This app is for configuring the [Mutation Mode: Civilizations and Leaders Abilities](https://steamcommunity.com/sharedfiles/filedetails/?id=1742519440) mod. This mod is actually v2.0, with the first version being purely randomized and no longer maintained due to technical limitations.

![App UI](https://i.imgur.com/Tb1Txqd.png)

The mod itself can work well without this app and function as v1.2 that give you random ability.

# Running and Configuring

You can [download the app here on GitHub](https://github.com/datvm/Civ6MutationMode/releases/download/Release-v1.0/MutationMode-Release-v1.zip).

On the first run, the app will try to detect some folder to run:

- You should have the game cache at `Documents\my games\Sid Meier's Civilization VI\Cache`, with the file `DebugGameplay.sqlite`. If you don't have these, please enter the game and start a map. Just start it and you should see the file and it's done.

- You need to have [the mod](https://steamcommunity.com/sharedfiles/filedetails/?id=1742519440) already downloaded. The game should detect the folder at `steamapps\workshop\content\289070\1742519440` (289070 is id of Civ 6 game, while 1742519440 is the id of the mod). There you should see `mutationmodeabilitieschooser.sql` file. If for some reason the app says it cannot write file there, probably because it's in Program Files (x86). If it's the case, please run it as administrator (if you don't trust me or the app, well, you can compile it from the code here, or just block it with firewall, this app does not need the Internet).