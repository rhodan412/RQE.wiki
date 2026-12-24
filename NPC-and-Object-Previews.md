# NPC and object previews

In the Quest Helper or Separate Focus panel, hover over a linked NPC name to see who to look for. An object link can show a picture of its surroundings or open a 3D model. The examples below include the model controls in RQE 12.1.7.0.

![Examples of RQE object and NPC preview windows](https://github.com/user-attachments/assets/971e4536-0a6a-405c-a054-eb6049097337)

*The South Point Station Valve object preview and The Grinder NPC model, shown beside their quest step.*

## Using the preview window

| To do this | Control |
| --- | --- |
| Move the whole window | Drag the title bar. |
| Reposition the subject | Drag inside the preview. |
| Zoom in or out | Turn the mouse wheel. |
| Rotate a 3D model | Hold **Shift** and drag. |
| Face the model forward again | Click the circular arrow. Your zoom and position stay the same. |
| Close only the viewer | Click its **X**. |

### Interactive NPC Viewer

Hover over a linked NPC name to preview its model. For **Peculiar Fish** (NPC 219430), click either side arrow to turn the fish **45°** at a time, or hold the arrow to keep turning. Zoom in to check its markings.

[![Peculiar Fish from the front, rotated to the side, and zoomed in on its markings](https://raw.githubusercontent.com/rhodan412/RQE/main/.github/images/12.1.7.0/RQE-Interactive-NPC-Viewer.png)](https://raw.githubusercontent.com/rhodan412/RQE/main/.github/images/12.1.7.0/RQE-Interactive-NPC-Viewer.png)

### Interactive 3D Object Viewer

Click a supported **3D object link** in a quest step. For *Olemba Seed Oil*, **Shift-drag down** to look at **Olemba Cones** (object 182541) from above, then scroll to see the outline up close.

[![Olemba Cones in the starting view, rotated to a top view, and enlarged](https://raw.githubusercontent.com/rhodan412/RQE/main/.github/images/12.1.7.0/RQE-Interactive-3D-Object-Viewer.png)](https://raw.githubusercontent.com/rhodan412/RQE/main/.github/images/12.1.7.0/RQE-Interactive-3D-Object-Viewer.png)

### Pictures and preview settings

A **2D object link** can show a picture bundled with RQE, like the valve near the top of this page. Pan and zoom to see the surroundings. Rotation is available on 3D models.

The preview normally closes when the active quest step changes, you focus another quest, or you clear the Quest Helper with **C**. It also closes when the Quest Helper no longer has searched or supertracked quest content. The preview can be disabled, resized, or repositioned under **Creature and Object Preview** in Frame Settings.

## Object names and IDs

The link text describes what to do. A bundled picture can use a different title to help you recognize the object. For example, a step might say **[parts on the ground]** while the picture is titled **Fizzcrank Spare Parts** and shows its numeric object ID.

Author-defined object keys beginning with a letter are only image identifiers. RQE hides those keys in the preview title. They are not Blizzard object IDs.

If an object preview says no bundled image was found, RQE does not have an image for that key. The link can still be useful as step text; a missing picture does not by itself mean the quest guidance is broken.

[Home](https://github.com/rhodan412/RQE/wiki) · [Quest Helper and Tracker](https://github.com/rhodan412/RQE/wiki/Quest-Helper-and-Tracker) · [Settings and controls](https://github.com/rhodan412/RQE/wiki/Settings-and-Controls)
