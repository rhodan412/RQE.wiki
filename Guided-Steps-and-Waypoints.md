# Guided steps and waypoints

## Follow a guided quest

For quests with authored RQE guidance, the Quest Helper displays the current step and the surrounding step list. Read the step text for what to do and where to go. RQE may advance when the relevant quest progress changes. Completing part of an objective is not always the same as moving to the next RQE step.

The experimental **StepIndex Forward/Back Controls** in Frame Settings move through steps of the same quest. To switch back to the quest you were following before, use [Return to Previous Quest](https://github.com/rhodan412/RQE/wiki/Quest-Helper-and-Tracker#return-to-previous-quest) in the Quest Helper header.

For a quest you haven't picked up, [search by ID or text](https://github.com/rhodan412/RQE/wiki/Getting-Started#find-a-quest-giver). When RQE has pickup details, step **0** identifies where to start. A linked name can open the [NPC Viewer](https://github.com/rhodan412/RQE/wiki/NPC-and-Object-Previews#interactive-npc-viewer).

## Waypoints and coordinates

The focused quest can show map coordinates, a distance, and a waypoint for the next destination when that information is available. Some step text contains clickable coordinates that create a waypoint. Waypoints are guidance, not proof that a quest objective has been completed. If a quest has no authored location or the game cannot resolve one, RQE may have no direction to display.

![RQE on-screen waypoint arrow, Quest Helper coordinates, and TomTom setting](https://github.com/user-attachments/assets/cdc91b10-1059-48d5-be92-7de4330e2da6)

*The on-screen arrow and distance point toward the authored step location. The Quest Helper shows its map and coordinates; TomTom waypoints can be enabled in General Settings.*

RQE can work alongside waypoint addons such as TomTom. If WaypointUI replaces RQE's chosen waypoint unexpectedly, see [Compatibility](https://github.com/rhodan412/RQE/wiki/Troubleshooting-and-Compatibility#known-addon-interactions).

## Quest-aware buttons and macros

The **Magic Button** beside the Quest Helper changes with the step. For an eligible pickup it can target a nearby quest giver. On other steps it might use an item, show a cooldown, or offer an extra action. Click the button yourself to perform the action. If the step has no suitable action, the button may be absent.

![RQE quest-aware action button and macro examples](https://raw.githubusercontent.com/rhodan412/RQE/main/.github/images/quest-aware-actions.png)

## Interactive item and spell links

Hover over a highlighted item or spell to see its in-game tooltip. For a collection step, hover over the quest ID or name to check [what you're missing](https://github.com/rhodan412/RQE/wiki/Quest-Helper-and-Tracker#what-am-i-missing). Open the [Quest Shopping List](https://github.com/rhodan412/RQE/wiki/Quest-Shopping-List) to compare supplies across quests.

![RQE linked quest items and spells with tooltips](https://github.com/user-attachments/assets/5892a54b-3f6e-475e-8088-737b34e58be6)

## Finding a group

For eligible quests, RQE offers group-search controls from the quest interface. The available activity and results depend on World of Warcraft's group-finder data; not every quest has a matching listing.

## Quest lookup and reference links

Right-click a quest in the Quest Helper or Quest Tracker for **Show Wowhead Link** and **Search Warcraft Wiki**. RQE opens a movable in-game dialog with the quest name and a focused, selected address: press **Ctrl+C** to copy it into your browser. Press **Escape** or the **X** to close the dialog. Other available actions, such as **View Quest** and **Print Questline**, depend on the quest and game data. [Watch the quest lookup demonstration](https://www.youtube.com/watch?v=0jAIiBSai3I).

[![RQE Wowhead and Warcraft Wiki copy dialogs](https://github.com/user-attachments/assets/6c8648f6-c208-40b9-bdca-aa2f6927d118)](https://github.com/user-attachments/assets/6c8648f6-c208-40b9-bdca-aa2f6927d118)

[Home](https://github.com/rhodan412/RQE/wiki) · [Quest Helper and Tracker](https://github.com/rhodan412/RQE/wiki/Quest-Helper-and-Tracker) · [Troubleshooting](https://github.com/rhodan412/RQE/wiki/Troubleshooting-and-Compatibility)
