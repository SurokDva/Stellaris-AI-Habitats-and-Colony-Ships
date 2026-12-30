AI Habitats and Colony Ships 0.1, for Stellaris 4.6.2 "Corona Borealis"
By DeMinimus. Claude-assisted.

Three rules in the game's files often keep its AI from building habitats, or from settling those it has. This mod loosens them, for AI empires only. The AI gets nothing for free: it decides on every habitat and every
colony ship itself, pays the game's price and waits the game's time.
Only the colony ships (3), without the two changes to habitats: the folder "Colony Ship only mod" in this mod's GitHub repository. Use one of the two, not both.

WHAT IT CHANGES
1. Old empty habitats no longer block new ones.
   The game's AI starts no habitat while any habitat within its borders is empty. Some stay empty for decades. Here a habitat that has stood empty for more than five years no longer counts, as long as the empire has a
   colony younger than ten years. When added to a running game the count starts at the next 1 January, so the first ones stop counting after five to six years.
   The game's other conditions stay: no war before the mid-game, no crisis next door, no money set aside for habitats while a world is planned for settling (in practice that hardly
   holds the AI back), and the rest.
2. Habitats may stand beside an outpost.
   Unless an empire has the origin Void Dwellers or Voidforged or the perk Voidborn, the game's AI gives a habitat no weight in a system whose starbase is smaller than a starport. Here such a system has a tenth of the weight, so
   systems with a starport still come first in most cases.
3. Colony ships from the store.
   The game's AI orders a colony ship only while its monthly balance of what the ship costs (food, minerals or energy) is above zero and its energy upkeep, armies left out, is under 94.3% of its energy income. Its stores do
   not count, so even rich empires often leave worlds and habitats empty. Here a store that covers the monthly loss for eleven years or more counts too: more than 10,000 at a loss under 75 a month, 20,000 under 150, 40,000 under
   300. From the store only while no finished colony ship is waiting or on its way; script cannot see ships on order, so now and then two are in service at once. With a positive energy balance the 94.3% no longer
   matter, with or without a store. While a world is planned, up to 4.5% of a small and 0.9% of a large energy income is set aside for the upkeep of these ships and is not there for new warships.

WHAT IT DOES NOT DO
It does not help an empire that is short of energy or food without a large store. It does not raise the AI's limit on habitats. For empires
that pay for colony ships in alloys (Infernals) the alloys in store do not count. It changes nothing for an empire that a player leads.

TESTED
Test games without a player, difficulty Grand Admiral, Stellaris 4.6.2, all with our telemetry mod, which only writes to the log.
By itself, on the game's own AI: one run from 2280 to 2400, started from a save of an earlier game, against that game from the same day on and three more games from the same start in 2201. None of the four had
these changes; three of them ran with one more of our mods.
  - Habitats built: 157, against 88 in the game it was started from and 102, 60 and 93 in the others. Settled: 152, against 84, 104, 52 and 89. This run had more AI empires than three of
    the four; per empire and year both are 1.6 times the mean of the four.
  - 1: AIs whose only empty habitats were old ones began 26 habitats, 47 per 100 empire-years; AIs with no empty habitat began 20 per 100 in the same run.
    In six games without the mod it was 0.3 (only habitats empty for ten years or more) against 9.7.
  - 2: 54 of the 179 habitats begun by the AIs concerned stood in a system without a starport.
  - 3: an AI planned to settle a world, the game's rule forbade the colony ship, but its stores or its energy balance would do for this mod. A ship was on order in 58 of 143 such cases, looked at every 1 January.
    Looked at every ten years: 6 of 16, and 6 of 104 in five games without the mod.
  - Of the habitats that only 1 or 2 made possible, all 45 that were finished by 2390 were settled by 2400.
What this run did not show:
  - Stronger AI empires. The economy, technology and fleet power of all AI empires added up were within the range of chance in 2400; fleet power was the lowest of the five games.
  - More colonies on planets: 46 founded, against 53, 51, 75 and 56.
  - The same gain in other galaxies. This one was chosen because old empty habitats stop the AI most often there, so expect less elsewhere.
  - A lasting lead. From 2400 to 2440 this run built 20 habitats, the others 49, 11, 21 and 20. By 2440 it had 177, against 137, 113, 81 and 113; per empire and year that is no longer beyond chance.
Two AI empires with colony ships that only this mod allowed ran short of energy in the ten years after. Both were short of it in the game without the mod too: 162 and 127 months under 1,000 energy here, 178 and 74 there.
As a part of our larger mod AI Fundamentals, beside the mods Stellar AI and Stellar AI Ship Designs and our patch, from 2200 to 2400: 37 of 145 habitats begun by the AIs concerned stood beside an outpost. More habitats or colonies in all were not shown there:
141 habitats built and 302 colonies, against 121 and 298 in the game before it, which had only 1.
Not tested: other galaxies with this mod by itself, a game with it from 2200, multiplayer, other difficulties than Grand Admiral.

INSTALL BY HAND
1. Put these files into a folder named pp_ai_habitats_colonies in the folder "mod" of your Stellaris user folder (Documents/Paradox Interactive/Stellaris/mod).
2. Beside that folder, not in it, make a text file pp_ai_habitats_colonies.mod: a copy of descriptor.mod with one more line, the full path of the folder with forward slashes:
   path="<your Stellaris user folder>/mod/pp_ai_habitats_colonies"
3. Restart the launcher and add the mod to your playset.

USE WITH OTHER MODS
It restates three objects of the game: the megastructure habitat_central_complex, the trigger ai_should_build_habitats and the economic category colonies. A mod that changes one of them too clashes with it.
Do not use it together with AI Fundamentals 0.25 or later, which holds these changes already (all three since 0.26).
It can be added to a running game. Taking it out of one has not been tried; what it leaves in the save are a mark and a count on habitats and one number on each AI empire, which nothing else reads.
At load the game writes three lines "Object with key ... already exists" to error.log, one for each of the three objects. That is normal.
After a game patch the three copies have to be compared with the game's new files.

SWITCHES (console, no restart; "remove_global_flag" switches back on)
  effect set_global_flag = pp_hcs_off_empty       1: every empty habitat blocks again
  effect set_global_flag = pp_hcs_off_outposts    2: no habitat beside an outpost again
  effect set_global_flag = pp_hcs_off_ships       3: the store opens nothing for colony ships any more (their energy upkeep keeps its own entry, which then goes by a positive energy balance alone)

FILES
  1: common/megastructures/~~pp_hcs_habitat.txt (first change), common/scripted_triggers/~~pp_hcs_habitat_rule.txt, common/scripted_effects, common/on_actions, events
  2: common/megastructures/~~pp_hcs_habitat.txt (second change)
  3: common/ai_budget, common/economic_categories
  The triggers of all three are in common/scripted_triggers/pp_hcs_triggers.txt.
You may use this code in your own mod. Please rename the prefix pp_hcs, so that the two mods do not clash.

THANKS
To Bristlecone Pine, whose question on Discord about AI habitats that stay empty and are missing beside outposts is the reason for this stand-alone version.

CHANGES
0.1 (2026-12-29)  First version.
