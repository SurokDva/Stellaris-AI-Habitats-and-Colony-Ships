AI Colony Ships 0.1, for Stellaris 4.6.2 "Corona Borealis"
By DeMinimus. Claude-assisted.

The colony ship part of the mod AI Habitats and Colony Ships 0.1 alone, without its two changes to habitats. For AI empires only. The AI gets nothing for free: it decides on every colony ship itself, pays the
game's price and waits the game's time.

WHAT IT CHANGES
The game's AI orders a colony ship only while its monthly balance of what the ship costs (food, minerals or energy) is above zero and its energy upkeep, armies left out, is under 94.3% of its energy income. Its stores do
not count, so even rich empires often leave worlds and habitats empty. Here a store that covers the monthly loss for eleven years or more counts too: more than 10,000 at a loss under 75 a month, 20,000 under 150, 40,000 under
300. From the store only while no finished colony ship is waiting or on its way; script cannot see ships on order, so now and then two are in service at once. With a positive energy balance the 94.3% no longer
matter, with or without a store. While a world is planned, up to 4.5% of a small and 0.9% of a large energy income is set aside for the upkeep of these ships and is not there for new warships.

WHAT IT DOES NOT DO
It changes nothing about where and when the AI builds habitats: one that stays empty still keeps the AI from building another, and systems with an outpost still get none from most empires. It does not help an empire
that is short of energy or food without a large store. For empires that pay for colony ships in alloys (Infernals) the alloys in store do not count. It changes nothing for an empire that a player leads.

TESTED
This version by itself has not been run in the game. Its code is word for word that of the full mod. What was seen of it, without a player, on Stellaris 4.6.2, difficulty Grand Admiral:
  - Alone, as a test mod with the same code but for the switch and an exception for nomads: two saves, of 2350 and 2380, ten years each with it and without it. A test script had filled the stores of 15 AI empires. All countries
    built 76 colony ships with it, 23 without. AIs that the game's rule forbade a colony ship ordered 5.0 per 100 months (55 in 1,101), without it 0.3 (5 in 1,544); those that the rule allowed one ordered 6.1 with it, 5.4 without.
    Of 34 ships of such AIs that had two years or more, 28 landed on a world.
  - With the stores that AIs have of their own, as a part of the full mod, one run from 2280 to 2400: an AI planned to settle a world, the game's rule forbade the colony ship, but its stores or its energy balance would do for
    this mod. A ship was on order in 58 of 143 such cases, looked at every 1 January. Looked at every ten years: 6 of 16, and 6 of 104 in five games without the mod.
What was not shown:
  - More colonies. In that run AIs founded 46 colonies on planets, against 53, 51, 75 and 56 in four games without the mod. Expect little: our own estimate, from saves without the mod, is 4 to 12% more colony ships.
  - More habitats. That run had more of them, but it held the two changes that are left out here.
  - Stronger AI empires.
What it can cost: in the test with filled stores three AI empires had two such ships in service at once, one of them for more than six years; without the mod it was one empire, for half a year. In the long run two AI empires with colony ships that only the mod allowed ran short of
energy in the ten years after; both were short of it in the game without the mod too.
Not tested: a long game with this version by itself, multiplayer, other difficulties than Grand Admiral.

INSTALL BY HAND
1. Put these files into a folder named pp_ai_colony_ships in the folder "mod" of your Stellaris user folder (Documents/Paradox Interactive/Stellaris/mod).
2. Beside that folder, not in it, make a text file pp_ai_colony_ships.mod: a copy of descriptor.mod with one more line, the full path of the folder with forward slashes:
   path="<your Stellaris user folder>/mod/pp_ai_colony_ships"
3. Restart the launcher and add the mod to your playset.

USE WITH OTHER MODS
It restates one object of the game, the economic category colonies. A mod that changes it too clashes with it.
Use either this mod or AI Habitats and Colony Ships, not both: the full mod holds this change already. So does AI Fundamentals 0.26 or later.
It can be added to a running game. Taking it out of one has not been tried; its script writes no flag and no variable into the save.
At load the game writes one line "Object with key: colonies already exists" to error.log. That is normal.
After a game patch the copy has to be compared with the game's new file.

SWITCH (console, no restart; "remove_global_flag" switches back on)
  effect set_global_flag = pp_hcs_off_ships       the store opens nothing for colony ships any more (their energy upkeep keeps its own entry, which then goes by a positive energy balance alone)

FILES
  common/ai_budget: six budget entries for colony ships
  common/economic_categories: the game's category of the colony ships without one line
  common/scripted_triggers: the three conditions
You may use this code in your own mod. Please rename the prefix pp_hcs, so that the two mods do not clash.

THANKS
To Bristlecone Pine, whose question on Discord about AI habitats that stay empty led to the mod that this one is a part of.

CHANGES
0.1 (2026-12-29)  First version.
