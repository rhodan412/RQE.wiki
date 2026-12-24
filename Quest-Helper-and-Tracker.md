# Quest Helper and Quest Tracker

Use the Helper for one quest and the Tracker to choose among several. The examples include RQE 12.1.7.0 controls that older versions may lack.

[Previous quest](#return-to-previous-quest) · [Missing items](#what-am-i-missing) · [Notes](#personal-quest-notes) · [Guidance labels](#guidance-coverage) · [Filters](#quest-tracker-filters) · [Scrolling](#scrolling)

| Frame | Primary use |
| --- | --- |
| **Quest Helper** (`RQEFrame`) | Details and guidance for one focused or searched quest |
| **Quest Tracker** (`RQEQuestFrame`) | Watched quests, live scenario stages, tracked profession recipes, and achievement progress |

## Quest Helper

Supertrack a quest to see its name, ID, objectives, and available directions in the Helper. Hover over the name or ID for rewards and help with the current step. In *The Voidspire*, the tooltip shows which objectives remain and which rewards you can choose.

The **Separate Focus** panel holds the current instruction. In *Gasping Plea*, the first lines tell you where to take the fish. [Scroll inside the panel](#scrolling) to reveal the extra action you need at the water's edge.

[![The Voidspire tooltip and Gasping Plea instructions before and after scrolling the step panel](https://raw.githubusercontent.com/rhodan412/RQE/main/.github/images/12.1.7.0/RQE-Quest-Context-and-Guided-Steps.png)](https://raw.githubusercontent.com/rhodan412/RQE/main/.github/images/12.1.7.0/RQE-Quest-Context-and-Guided-Steps.png)

You can also [look up a quest outside your log](https://github.com/rhodan412/RQE/wiki/Getting-Started#find-a-quest-giver). Clearing the Helper with **C** closes its linked previews. Closing a preview with its own **X** leaves the quest in place.

### Return to Previous Quest

After switching quests, hover over the **curved arrow with an exclamation mark** in the Quest Helper header. The tooltip names the previous quest and shows its ID. Click to track it again and bring it back into focus.

RQE remembers one previous quest per character. Previewing a search result leaves that choice intact. If the quest is gone, tracking is still loading, or you're in combat, check the tooltip for the reason. The current quest stays in view if RQE can't switch.

### What am I missing?

Hover over the quest ID, name, or a tracked objective. **What am I missing?** summarizes unfinished work, such as an item count, a location check, or whether you can turn in the quest.

For *It's Called Silvermoon* (93707), the objective shows **3/10 Brilliant Silver Ore**. The tooltip says **7 left** and the current step says **Collect 7**. Those are the same seven pieces. Click the bag in the Helper to compare them with the supplies for your other quests in the [Quest Shopping List](https://github.com/rhodan412/RQE/wiki/Quest-Shopping-List).

[![Three of ten Brilliant Silver Ore collected, seven left in the tooltip and seven to collect in the Helper](https://raw.githubusercontent.com/rhodan412/RQE/main/.github/images/12.1.7.0/RQE-What-Am-I-Missing.png)](https://raw.githubusercontent.com/rhodan412/RQE/main/.github/images/12.1.7.0/RQE-What-Am-I-Missing.png)

### Personal quest notes

1. Right-click the quest ID or name in the Quest Helper and choose **Create Personal Note**.
2. Type your reminder and click **Save**. For *Gasping Plea*, you might write “Use the fish button when you reach the kobyss camp.”
3. Hover over the ID or name to read the note in the tooltip. For a longer note, choose **Edit Personal Note** to read or change the full text.

[![The Gasping Plea quest menu, Personal Note editor, and saved reminder above the remaining objective](https://raw.githubusercontent.com/rhodan412/RQE/main/.github/images/12.1.7.0/RQE-Personal-Quest-Notes.png)](https://raw.githubusercontent.com/rhodan412/RQE/main/.github/images/12.1.7.0/RQE-Personal-Quest-Notes.png)

Each quest has one account-wide note, shared across characters and profiles. **Delete** followed by **Confirm** removes it for all of them. **Cancel** leaves your saved text alone.

## Quest Tracker

Enter a word such as `booterang` and click **Search** to find matching quests in your log, including ones you weren't watching. Click **Restore** beside Search to bring back your pre-search selection. Right-click a quest for **Show Wowhead Link** or **Search Warcraft Wiki**, then [copy the address](https://github.com/rhodan412/RQE/wiki/Guided-Steps-and-Waypoints#quest-lookup-and-reference-links).

[![The Booterang search result, a selected Wowhead URL, and the Quest Tracker filter menu](https://raw.githubusercontent.com/rhodan412/RQE/main/.github/images/12.1.7.0/RQE-Find-Quests-and-References.png)](https://raw.githubusercontent.com/rhodan412/RQE/main/.github/images/12.1.7.0/RQE-Find-Quests-and-References.png)

### Guidance coverage

Look above the objectives in the Tracker or beside the quest ID in the tooltip. The label tells you what help is available. It can change as your quest progresses.

| Label | What it means | Example in the picture |
| --- | --- | --- |
| **Live** | Blizzard supplies directions or a waypoint for this active quest on Retail or Classic Forever. | Anchoring the Defense |
| **Guided** | RQE has written instructions or a destination for the quest. | Test Your Strength |
| **Partial** | RQE lists the quest, but there are no usable steps or live directions right now. You can still track progress. | Research Console: Exploring the Void |

[![Three Tracker rows with their Live, Guided and Partial labels explained](https://raw.githubusercontent.com/rhodan412/RQE/main/.github/images/12.1.7.0/RQE-Quest-Guidance-Coverage.png)](https://raw.githubusercontent.com/rhodan412/RQE/main/.github/images/12.1.7.0/RQE-Quest-Guidance-Coverage.png)

Use [Smart Tracking](https://github.com/rhodan412/RQE/wiki/Settings-and-Controls#common-choices) to show labels in tooltips, in the Tracker, or only on the supertracked quest in the Tracker.

### Quest Tracker filters

Click the **funnel** in the Tracker header. Counts show how many quests match each choice. If you have RQE Contribution loaded, the menu also includes **Contribution**.

- **Track quests** replaces the current selection of watched quests once. Try **Ready for turn-in** before heading back to town. **Campaign** lets you pick one storyline. **More filters** opens choices by zone, quest type, or quest line.
- **Automatic** keeps the list updated. Combine categories such as **Daily / Weekly** and **Instance**, or use **Auto-track current zone** on its own. A one-time selection turns automatic filters off. Retail also offers **Meta**, **Meta / Daily / Weekly**, **Auto-track Campaign**, and **Auto-track Meta**.
- **Restore previous tracking** brings back the saved selection from before the filter change. Use the separate **Restore** beside the search field to undo a text search.
- **Sorting** explains how RQE orders quests by proximity. **Untrack quest-log quests** removes watches and leaves the quests in your log.

[![Compact Track quests and Automatic sections with Campaign and More filters submenus](https://raw.githubusercontent.com/rhodan412/RQE/main/.github/images/12.1.7.0/RQE-Track-Quests-from-Compact-Filters.png)](https://raw.githubusercontent.com/rhodan412/RQE/main/.github/images/12.1.7.0/RQE-Track-Quests-from-Compact-Filters.png)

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
