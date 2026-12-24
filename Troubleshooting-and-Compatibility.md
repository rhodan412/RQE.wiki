# Troubleshooting and compatibility

## Quick checks

| What you see | What to check |
| --- | --- |
| No Quest Helper or Tracker | Try `/rqe toggle` or left-click the minimap/Data Broker launcher. Check the frame visibility and **hide when empty** settings. |
| A quest has no guided steps | Check the [guidance label](https://github.com/rhodan412/RQE/wiki/Quest-Helper-and-Tracker#guidance-coverage). **Live** uses Blizzard's directions. **Partial** means there are no step directions available right now. |
| A search shows a quest I can't pick up | A [lookup](https://github.com/rhodan412/RQE/wiki/Getting-Started#find-a-quest-giver) can show a completed quest. Check the character's completion status and prerequisites. |
| I can't switch back to a quest | Hover over **Return to Previous Quest** for the reason. Wait until combat ends and tracking finishes loading. The quest must still be available to this character. |
| I can't find the new bag or return button | The examples show RQE 12.1.7.0. Check your installed add-on version. |
| Auctionator doesn't start a search | Open the Auction House, enable a compatible Auctionator version, and check at least one tradeable shortage. [Review the search steps](https://github.com/rhodan412/RQE/wiki/Quest-Shopping-List#search-with-auctionator). |
| No direction or waypoint | The active step may not have coordinates, or a map location may not be available. Check that the expected quest and step are focused. |
| No NPC or object preview | Check **Show previews on mouseover** in Frame Settings. Hover over a linked NPC or click a supported 3D object link. [2D pictures and 3D models](https://github.com/rhodan412/RQE/wiki/NPC-and-Object-Previews) depend on the data available for that link. |
| A frame will not drag or resize | Right-click it and check whether **position and size** are locked. You can still change numeric layout settings while locked. |
| The theme looks partly updated | After changing Azure & Gold, use `/reload` so all frames are rebuilt in the chosen style. |
| No colored scrollbar | It only appears when that panel has content to scroll. The Helper and Separate Focus colored thumbs are shown with Azure & Gold; the Config Window is always themed. |

## Known addon interactions

**World Quest Tracker:** With RQE and World Quest Tracker enabled together, some quests may appear as both world quests and regular quests. This has not been reproduced with either addon alone, and there is no confirmed workaround yet. Both can still be used if you can tolerate the duplicate entries.

**Carbonite Quests:** If turn-ins behave oddly through Blizzard's tracker, RQE's addon notes recommend unchecking Carbonite's **Hide Quest Watch Window** and **Hide Blizzards Quest Track Window** options under Watch Options.

**WaypointUI:** RQE's addon notes recommend disabling **Auto-Replace Waypoint** if WaypointUI keeps replacing the destination RQE chose.

## Report a problem

Please [open a GitHub issue](https://github.com/rhodan412/RQE/issues) with your WoW client (Retail, Classic/Season of Discovery, Classic Forever, or TBC Anniversary), RQE version, the quest name or ID, what you expected, what happened, and the steps to reproduce it. Say whether the issue also occurs with other quest or waypoint addons disabled. A screenshot and any Lua error text are helpful; remove private information before posting.

[Home](https://github.com/rhodan412/RQE/wiki) · [Getting started](https://github.com/rhodan412/RQE/wiki/Getting-Started) · [Settings and controls](https://github.com/rhodan412/RQE/wiki/Settings-and-Controls)
