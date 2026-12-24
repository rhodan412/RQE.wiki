# Getting started

## Install and enable RQE

1. Install the RQE release for your World of Warcraft client from [CurseForge](https://www.curseforge.com/wow/addons/rqe-rhodans-quest-explorer/files). RQE has Retail, Classic Era/Season of Discovery, Classic Forever, and TBC Anniversary builds.
2. At the character-selection screen, open **AddOns** and make sure RQE is enabled. Enter the game.
3. If the frames are hidden, type `/rqe toggle`, or left-click RQE's minimap button or Data Broker launcher.

## Show a quest

Supertrack a quest in WoW. The **Quest Helper** focuses on that quest, while the **Quest Tracker** lists the quests you're watching. If you want to find something already in your log, use [Tracker search](https://github.com/rhodan412/RQE/wiki/Quest-Helper-and-Tracker#quest-tracker).

## Find a quest giver

1. Click the **magnifying glass** in the Quest Helper. If you know the quest ID, enter it and click **Track**.
2. If you only know part of the title, description, or objective, type that text and press **Enter**. Check chat for matches, enter the ID you want, then click **Track**.
3. For a quest outside your log with a pickup step in RQE's database, look for **step 0**. Hover over the linked NPC name to see [who to look for](https://github.com/rhodan412/RQE/wiki/NPC-and-Object-Previews). If the quest is available to your character, you can follow the [TomTom arrow](https://github.com/rhodan412/RQE/wiki/Guided-Steps-and-Waypoints#waypoints-and-coordinates) with TomTom installed and enabled. Use the **Magic Button** to target the giver nearby when the step offers a targeting macro.

[![Searching for quest 86833 and previewing the pickup step for A Bulwark Remade, with Alonsus Faol, a targeting button and TomTom waypoint](https://raw.githubusercontent.com/rhodan412/RQE/main/.github/images/12.1.7.0/RQE-Look-Up-a-Quest-Beyond-Your-Log-Two-Panels.png)](https://raw.githubusercontent.com/rhodan412/RQE/main/.github/images/12.1.7.0/RQE-Look-Up-a-Quest-Beyond-Your-Log-Two-Panels.png)

In this example, **86833** finds *A Bulwark Remade*. The Helper shows Alonsus Faol in Silvermoon City and also says this character has already completed the quest. A lookup lets you inspect the route. It doesn't accept the quest or bypass its prerequisites.

To resume your last active quest, use [Return to Previous Quest](https://github.com/rhodan412/RQE/wiki/Quest-Helper-and-Tracker#return-to-previous-quest) in the Helper header.

## Useful first controls

| Action | How |
| --- | --- |
| Show available chat commands | `/rqe` |
| Open RQE's registered settings panel | `/rqe config` |
| Show or hide the Quest Helper | `/rqe toggle` or `/rqe frame` |
| Toggle both main frames | Left-click the minimap button or Data Broker launcher |
| Open the launcher menu | Right-click the minimap button or Data Broker launcher |
| Open AddOn Settings | Shift-right-click the minimap button or Data Broker launcher |

The launcher menu also offers the standalone **Config Window**, **AddOn Settings**, and **Debug Log**. Shift-left-click toggles the Debug Log.

## Next steps

Read [Quest Helper and Tracker](https://github.com/rhodan412/RQE/wiki/Quest-Helper-and-Tracker) to understand the two windows, then [Guided steps and waypoints](https://github.com/rhodan412/RQE/wiki/Guided-Steps-and-Waypoints) for the controls you use during a quest.

[Home](https://github.com/rhodan412/RQE/wiki) · [Troubleshooting](https://github.com/rhodan412/RQE/wiki/Troubleshooting-and-Compatibility)
