

# Quest Helper and Quest Tracker

RQE's two main frames have different jobs:

| Frame | Primary use |
| --- | --- |
| **Quest Helper** (`RQEFrame`) | Details and guidance for one focused or searched quest |
| **Quest Tracker** (`RQEQuestFrame`) | Watched quests, live scenario stages, tracked profession recipes, and achievement progress |

## Quest Helper

The Quest Helper can show the quest name and ID, map and coordinate information, a description and objectives, a **Separate Focus** panel for the active step, and the quest's step list. What appears depends on the quest and available data.

Supertracking a different quest changes the focus. You can also search for a quest, including one not in your log, to inspect available information. The **C** button clears the Quest Helper; it also closes a quest-linked NPC or object preview. Closing a preview with its own **X** does not clear the quest.

![RQE quest tooltip, Quest Helper, and scrollable step guidance](https://raw.githubusercontent.com/rhodan412/RQE/main/.github/images/quest-context-and-guided-steps.png)

## Quest Tracker

The Quest Tracker shows watched quests in a compact list with progress and other available details. Use its search and filter controls to find a quest; **Restore** returns from a filtered view. The Quest Tracker and Quest Helper can be shown or hidden independently in settings. The example below also shows a Wowhead link from a quest context menu; see [Quest lookup and reference links](https://github.com/rhodan412/RQE/wiki/Guided-Steps-and-Waypoints#quest-lookup-and-reference-links) for the copy-to-browser workflow.

![RQE tracker search, quest filters, and Wowhead reference link](https://github.com/user-attachments/assets/f9faa7fc-4b6e-4a00-b5a6-ad1a5500245a)

### Quest Tracker filters

The filter button opens a compact menu for common tracking choices. **More filters** opens the zone, quest-type, and quest-line choices; **Contribution** appears when RQE Contribution is loaded. The menu and its nested flyouts show quest counts where available.

[![RQE Quest Tracker filter menu](https://github.com/user-attachments/assets/66b316ab-a766-446a-b285-a2bfae439bb8)](https://github.com/user-attachments/assets/66b316ab-a766-446a-b285-a2bfae439bb8)

[![RQE Quest Tracker filter flyouts](https://github.com/user-attachments/assets/989ddfc5-667f-4f71-bd9f-afe60e834749)](https://github.com/user-attachments/assets/989ddfc5-667f-4f71-bd9f-afe60e834749)

### Live scenario stages

On Retail, RQE shows Blizzard's live stage widgets inside the Quest Tracker's **Scenario** section when **Mythic/Scenario Mode** is off (the default for new profiles). With Azure & Gold enabled, each activity gets a distinct stage background while its live information stays readable: Torghast shows its floor, deaths, Phantasma, and Anima Powers; timed events such as Superbloom show the current stage countdown and objective; and Delves show their tier, objectives, and weighted progress when available. The panel below combines screenshots from three separate activities.

[![Azure and Gold scenario artwork for Torghast, Superbloom, and Delves](https://github.com/user-attachments/assets/dc222588-1155-43be-92fd-ccd6ebb4c2c4)](https://github.com/user-attachments/assets/dc222588-1155-43be-92fd-ccd6ebb4c2c4)

Hover Torghast powers or Delve stage icons for Blizzard's details. The Torghast **Anima Powers** control opens the power list. During Mythic+ runs, this section can also show the run countdown, keystone and affixes, and death penalty. Enable **Mythic/Scenario Mode** if you prefer Blizzard's Objective Tracker during scenarios; RQE restores its tracker afterward. For the smoothest transition into and out of scenarios, we recommend leaving that option off and using RQE's Scenario section. See [Settings and controls](https://github.com/rhodan412/RQE/wiki/Settings-and-Controls) for the setting.

### Dungeon cards by difficulty

The Azure & Gold stage card uses different artwork for **Follower**, **Normal**, and **Heroic** dungeons. Each of these cards has a difficulty badge. **Mythic 0** and **Mythic+** both retain Blizzard's simpler card and have no added difficulty badge, keeping the name, timer, and run icons clear. The Mythic 0 tile below shows that shared Blizzard background; it is not a Mythic+ run screenshot.

[![Follower, Normal, Heroic, and Mythic 0 dungeon cards in RQE](https://github.com/user-attachments/assets/fdbad68e-5a98-448f-8dcc-776951eb2245)](https://github.com/user-attachments/assets/fdbad68e-5a98-448f-8dcc-776951eb2245)

Hover the badge in a Follower, Normal, or Heroic dungeon to see its difficulty and player-count details. Follower identifies the mode as **Follower Dungeon**; Normal and Heroic use Blizzard-style difficulty and group-size tooltips. The examples below pair each hovered badge with its tooltip.

[![Follower, Normal, and Heroic dungeon difficulty badge hover tooltips](https://github.com/user-attachments/assets/8f969fe9-807e-4741-acde-6b7698c7ff09)](https://github.com/user-attachments/assets/8f969fe9-807e-4741-acde-6b7698c7ff09)

### Azure & Gold card-style gallery

Each activity has its own artwork choices under **Themes**. Open a gallery to compare every style; the default for a new profile and that activity’s **Reset** button is named below. Mythic dungeon cards keep Blizzard’s artwork.

<details>
<summary>Follower dungeons — default: Gathered Camp</summary>

[![Azure & Gold follower dungeons card styles](https://github.com/user-attachments/assets/51e975e0-031e-4b7c-bbaa-027bd9593078)](https://github.com/user-attachments/assets/51e975e0-031e-4b7c-bbaa-027bd9593078)

</details>

<details>
<summary>Normal dungeons — default: Moonlit Passage</summary>

[![Azure & Gold normal dungeons card styles](https://github.com/user-attachments/assets/204b86af-eef1-44cb-b0e8-8f0afa3552d8)](https://github.com/user-attachments/assets/204b86af-eef1-44cb-b0e8-8f0afa3552d8)

</details>

<details>
<summary>Heroic dungeons — default: Sunward Citadel</summary>

[![Azure & Gold heroic dungeons card styles](https://github.com/user-attachments/assets/d4155ed5-d02c-4ec8-a1a3-3cee73eb31e9)](https://github.com/user-attachments/assets/d4155ed5-d02c-4ec8-a1a3-3cee73eb31e9)

</details>

<details>
<summary>Timed scenarios — default: Hourglass Sands</summary>

[![Azure & Gold timed scenarios card styles](https://github.com/user-attachments/assets/be152f2e-8fd0-4ca1-9e95-3a37115a41f0)](https://github.com/user-attachments/assets/be152f2e-8fd0-4ca1-9e95-3a37115a41f0)

</details>

<details>
<summary>Delves — default: Gilded Slate</summary>

[![Azure & Gold delves card styles](https://github.com/user-attachments/assets/c329e556-a052-4698-8ed0-90418393189a)](https://github.com/user-attachments/assets/c329e556-a052-4698-8ed0-90418393189a)

</details>

<details>
<summary>Torghast — default: Veiled Souls</summary>

[![Azure & Gold torghast card styles](https://github.com/user-attachments/assets/1b5c38ad-a36d-42f9-b25a-3256949358b3)](https://github.com/user-attachments/assets/1b5c38ad-a36d-42f9-b25a-3256949358b3)

</details>

### Collapse tracker sections

Click the chevron on a section header to collapse its contents to a single header; click it again to expand. Campaign/Meta, Normal Quests, World Quests, Bonus Objectives, Task Quests, Profession, and Achievements can be controlled independently. Scenario has no section chevron. Other visible sections move up to fill the space, and each section remembers its state in the active profile. The Quest Tracker header has a separate control for minimizing the entire frame.

[![Quest Tracker sections collapsed and selectively expanded](https://github.com/user-attachments/assets/be383715-4699-49bf-960c-d6991f1d4e9b)](https://github.com/user-attachments/assets/be383715-4699-49bf-960c-d6991f1d4e9b)

To change which section appears first, use [Frame Settings → Tracker Section Order](https://github.com/rhodan412/RQE/wiki/Settings-and-Controls#tracker-section-order). Move sections with **Up** and **Down**, or restore the original order.

### Tracked profession recipes

In the default order, **Profession** sits above **Achievements** and lists each tracked recipe with its required materials and the amounts you have. Material counts turn green when you have enough to craft one recipe. Totals include usable material qualities in your bags and available banks. A tracked recipe keeps the Quest Tracker visible even when you are watching no quests or achievements.

[![Tracked recipe materials and tooltips](https://github.com/user-attachments/assets/e99fd348-0326-4666-b909-8fdf0a03423f)](https://github.com/user-attachments/assets/e99fd348-0326-4666-b909-8fdf0a03423f)

Hover a recipe title or ingredient for item details. Click either to open the profession recipe; unlearned recipes can be inspected too. **Shift+left-click** either to stop tracking that recipe.

### Tracked achievements

The **Achievements** section shows each tracked achievement's criteria. Numeric objectives include both current/required progress and the objective text, while achievements without usable criterion text show their description. Completed criteria appear in green. Hover a title for its achievement tooltip, including category, icon, and completed-criteria summary. Click the title to open the achievement, or **Shift+left-click** it to stop tracking in RQE.

[![Achievement criteria, numeric progress, and description fallback](https://github.com/user-attachments/assets/a37d24bc-d66c-45e6-916d-7b358d0f9199)](https://github.com/user-attachments/assets/a37d24bc-d66c-45e6-916d-7b358d0f9199)

The criteria list stays scrollable even for longer achievements. The feature image shows completed raid criteria in green and unfinished criteria in white.

## Scrolling

Use the mouse wheel over the Quest Helper to travel from the quest heading through objectives, the Separate Focus panel, and the steps below. With Azure & Gold enabled, a proportional **gold** thumb appears when there is content to scroll; drag it with the left mouse button as an alternative to the wheel.

The Separate Focus panel has its own **blue** thumb when its content overflows. Drag that thumb to scroll *within the panel*. With the pointer over the panel, a plain mouse wheel continues the main Quest Helper scroll; hold **Alt**, **Ctrl**, or **Shift** while wheeling to scroll the panel itself. The Quest Tracker likewise has a gold draggable thumb for long lists. Empty content does not need a visible thumb. The themed thumb colors are hidden with the theme off.

## Move, resize, or lock

Drag a frame by its title area and resize it with its corner grip while unlocked. Right-click the Quest Helper or Quest Tracker to lock or unlock its **position and size** independently. Locking prevents mouse movement and resizing; it does not disable scrolling or the settings controls. You can still adjust position and size numerically in AddOn Settings or the standalone Config Window. Both frames default to unlocked, and their lock choices are saved with the RQE profile.

[Home](https://github.com/rhodan412/RQE/wiki) · [Settings and controls](https://github.com/rhodan412/RQE/wiki/Settings-and-Controls) · [NPC and object previews](https://github.com/rhodan412/RQE/wiki/NPC-and-Object-Previews)