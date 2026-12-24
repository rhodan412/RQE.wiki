# Settings and controls

RQE offers both a registered **AddOn Settings** page and a separate **Config Window**. The Config Window is always styled in Azure & Gold; the in-game frames can use that theme or the basic appearance.

## Open settings

- Type `/rqe config` to open the registered settings panel.
- Right-click the minimap button or Data Broker launcher and choose **AddOn Settings** or **Config Window**.
- Shift-right-click the minimap button or Data Broker launcher to open AddOn Settings directly.

## Common choices

| Goal | Setting or control |
| --- | --- |
| Show or hide a main frame | General Settings: Quest Helper or Quest Tracker visibility |
| Hide an unused frame | General Settings: hide the Helper or Tracker when empty |
| Change the visual style | **Themes**: choose Basic or Azure & Gold; the choice applies immediately, or after combat ends |
| Choose activity card artwork | **Themes → Azure & Gold card styles**: pick a style for each activity or use its **Reset** button |
| Prevent accidental movement | Right-click each frame to lock position and size, or use the matching Frame Settings controls |
| Change location or dimensions | Frame Settings: screen anchor, offsets, width, and height |
| Reorder Quest Tracker sections | Frame Settings: **Tracker Section Order**; use **Up**, **Down**, or **Restore default order** |
| Choose the tracker used in scenarios | Frame Settings: **Mythic/Scenario Mode** |
| Choose where [guidance labels](https://github.com/rhodan412/RQE/wiki/Quest-Helper-and-Tracker#guidance-coverage) appear | **Smart Tracking** → **Show guidance coverage in tooltips** and **Show guidance coverage in Quest Tracker**. To limit Tracker labels, enable **Only show tracker coverage for the supertracked quest**. |
| Change preview behavior | **Frame Settings** → **Creature and Object Preview** → **Show previews on mouseover**. Adjust the anchor, offsets, and size here. |
| Move through steps manually | Frame Settings: experimental StepIndex Forward/Back Controls |
| Adjust text | Font Settings |
| Use a different saved setup | Profiles |

The Quest Helper and Quest Tracker lock independently and default to unlocked. Locking blocks dragging and mouse resizing, but numeric position and size settings remain usable. Lock choices are saved in RQE's profile data with the other settings.

The Config Window examples below show frame and preview layout, font presets, and profiles. The screenshots are from the Azure & Gold interface; available settings may vary by client.

![RQE frame, font, and profile configuration examples](https://github.com/user-attachments/assets/c581fe08-874f-4eae-8009-19be32341c67)

## Themes and card styles

Open **Themes** from AddOn Settings or the Config Window to choose **Basic** or **Azure & Gold**. The two previews show the Quest Helper and Tracker in each theme. Switching themes updates the visible frames without a UI reload; if you are in combat, the change applies when combat ends. The choice belongs to the active profile.

[![RQE Basic and Azure & Gold theme comparison](https://github.com/user-attachments/assets/9ba5b5eb-ee3e-4dfa-ae27-bb54fac7b7bb)](https://github.com/user-attachments/assets/9ba5b5eb-ee3e-4dfa-ae27-bb54fac7b7bb)

With Azure & Gold selected, the Themes page also shows separate card-style controls for Follower, Normal, and Heroic dungeons, timed scenarios, Delves, and Torghast. Each group previews its selected artwork and has its own **Reset** button. These choices are saved with the profile; [compare all card styles in the Tracker gallery](https://github.com/rhodan412/RQE/wiki/Quest-Helper-and-Tracker#azure--gold-card-style-gallery).

[![RQE Azure & Gold card-style settings](https://github.com/user-attachments/assets/a6524991-d724-4ec9-a811-b83621a12e1e)](https://github.com/user-attachments/assets/a6524991-d724-4ec9-a811-b83621a12e1e)

## Tracker section order

Open **Frame Settings → Tracker Section Order** in either settings interface. Use **Up** and **Down** to rearrange Scenario, Campaign/Meta, Normal Quests, World Quests, Bonus Objectives, Task Quests, Profession, and Achievements. Changes apply immediately and are saved with the active profile. **Restore default order** returns to the original arrangement.

[![Tracker Section Order controls in Frame Settings](https://github.com/user-attachments/assets/de5a23fb-22de-49dd-b6a5-9f78a87f2543)](https://github.com/user-attachments/assets/de5a23fb-22de-49dd-b6a5-9f78a87f2543)

Each Tracker section except Scenario also has a header chevron to collapse or expand its contents independently. See [Quest Helper and Tracker](https://github.com/rhodan412/RQE/wiki/Quest-Helper-and-Tracker#collapse-tracker-sections) for an illustrated example.

## Scenario tracker choice

**Frame Settings → Mythic/Scenario Mode** chooses the tracker used in scenarios, including Mythic dungeons. Leave it unchecked (the default for new profiles) to keep RQE's Quest Tracker active and show supported live stage widgets in its **Scenario** section. Check it to use Blizzard's Objective Tracker during scenarios; RQE returns to its usual tracker afterward. This choice is saved with the active profile. See the [illustrated scenario guide](https://github.com/rhodan412/RQE/wiki/Quest-Helper-and-Tracker#live-scenario-stages) for Torghast, Superbloom, and Delve examples.

## Scrollbars and theme

With Azure & Gold active, long content gets narrow, draggable colored scroll thumbs: gold on the Quest Helper and Quest Tracker, blue inside Separate Focus. The thumb length reflects how much of the content is visible, with a minimum grab size. The standalone Config Window has a gold thumb regardless of the theme chosen for the other frames. Mouse-wheel scrolling works as well. The colored thumbs do not appear for empty content, and the Quest Helper/Separate Focus themed thumbs are hidden in the basic appearance.

## Launcher controls

The minimap button and a compatible Data Broker display offer the same main actions: left-click toggles frames, right-click opens a menu, shift-left-click toggles the Debug Log, and shift-right-click opens AddOn Settings. You can show or hide the minimap button and adjust its position in General Settings.

[Home](https://github.com/rhodan412/RQE/wiki) · [Getting started](https://github.com/rhodan412/RQE/wiki/Getting-Started) · [Troubleshooting](https://github.com/rhodan412/RQE/wiki/Troubleshooting-and-Compatibility)
