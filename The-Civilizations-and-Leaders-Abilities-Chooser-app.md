This app is for configuring the [Mutation Mode: Civilizations and Leaders Abilities](https://steamcommunity.com/sharedfiles/filedetails/?id=1742519440) mod. This mod is actually v2.0, with the first version being purely randomized and no longer maintained due to technical limitations.

![App UI](https://i.imgur.com/Tb1Txqd.png)

The mod itself can work well without this app and function as v1.2 that give you random ability.

# Running and Configuring

You can [download the app here on GitHub](https://github.com/datvm/Civ6MutationMode/releases/download/Release-v1.0/MutationMode-Release-v1.zip).

On the first run, the app will try to detect some folder to run:

- You should have the game cache at `Documents\my games\Sid Meier's Civilization VI\Cache`, with the file `DebugGameplay.sqlite`. If you don't have these, please enter the game and start a map. Just start it and you should see the file and it's done.

- You need to have [the mod](https://steamcommunity.com/sharedfiles/filedetails/?id=1742519440) already downloaded. The game should detect the folder at `steamapps\workshop\content\289070\1742519440` (289070 is id of Civ 6 game, while 1742519440 is the id of the mod). There you should see `mutationmodeabilitieschooser.sql` file. If for some reason the app says it cannot write file there, probably because it's in Program Files (x86). If it's the case, please run it as administrator (if you don't trust me or the app, well, you can compile it from the code here, or just block it with firewall, this app does not need the Internet). If you cannot find the file anywhere, refer this wiki page about [Locating the Mod location](https://github.com/datvm/Civ6MutationMode/wiki/Locate-Mod-folder-location).

# Features

## The Civs and Leaders List

To the left, you can see two lists, one for Civilizations and one for Leaders. When you click on any of them, you see their original abilities on the lower right. The change list is on the top and if it is empty, that means the civ/leader will not be changed by the mod (they keep their original abilities).

## Auto/Quick Randomize

You should see the Randomize button on the top-left. When you click it, the Random options will show up:

![Random options window](https://i.imgur.com/aZLQBhq.png)

You can check to randomize either Civilization or/and Leader Abilities. If you want to add also their original abilities, check the 3rd box. Note that if you have performed any manual/auto changes before, they will be lost.

The seed is in case you want to perform the same random as before. Same seed = same result for the same data (Leaders and Civilizations list). Note that this seed will work even if you choose only Civ or Leader Random or both.

If you click Randomize, you will see that the entire list is green. Green items are items that will be changed by the mod if you apply. *Please note changes in the app does **NOT** take effect until you click **Apply to Mod** button.*

When you click **Apply to Mod** button, it's ready. You just need to start a new game or load a save file, the mod effect will take place. Do note that if you change the mod mid-game, all the changes will affect your save files also. Basically, effect on map load. **You do NOT have to restart the game/app.**

## Manual Edit

You can also change specific Leaders or Civilizations as you please. There is no limit on how many Abilities you can have for each, but it may be unstable for "weird" Abilities combos. Just choose a Civ/Leader that you want to give abilities and click Add Abilities. Now you should see the Traits Window.

![](https://i.imgur.com/YdItZu7.png)

Choose as many as Civ/Leader as you want on the left, and check all abilities you want to add on the right, then click *Add these Abilities*. Now you should see them on the main window.

The other features for editing is pretty self-explanatory. Remember to click **Apply to Mod** if you want them to take effect.

## Revert to Default Mod File

If you find using the app not desirable, you can click this option on the top Toolbar. This will replace the mod file to the original one, and work as v1.2 mod (random abilities for every Leader every time you load the map).

# Profiles

Profiles are files that can be shared quickly between friends, or to keep some interest combo you like to use later. The file extension is mpf (Mutation Profile), but they are just text JSON files. You can use Import Profile and Export Profile to open/save them.

The app itself uses a default profile and is automatically save/load on closing/opening. Using profile, you can use the mod in Multiplayer without desync (remember to use the same mod, and both need to import the same profile, and click Apply to Mod).

# Other Mod Compatible

Both the Mod and App works well with other mods that give new Civilization/Leaders. For example, I use Sukritact's [Narai](https://steamcommunity.com/sharedfiles/filedetails/?id=1734072409) and [Ramkhamhaeng](https://steamcommunity.com/sharedfiles/filedetails/?id=884825964) mods, both adding the Siam Civilization.

However, when you add/remove a mod with new Civ/Leader, please load a map so `DebugGameplay.sqlite` get updated. Just create a new game and when you get into the Start screen, it's already done, you can use the app with the new Civ/Leader.