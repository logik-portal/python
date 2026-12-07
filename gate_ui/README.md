# GateUI

**Script Version:** 1.1.0  
**Flame Version:** 2027  
**Written by:** Michael Vaglienty  
**Creation Date:** 11.24.26  
**Update Date:** 12.06.26  

**License:** MIT License (MIT) - see LICENSE file for details

**Script Type:** Batch

## Description

Pop-up radial gate menu for Batch, based on the gate UI in Autodesk Toxik.<br><br>
The gate opens at the cursor with a hotkey in the Batch tab (Alt-` unless another is set in the Gate UI Setup window).<br><br>
A separate gate can be set up for each view in the Batch tab: the Batch schematic, the Action schematic, the GMask Tracer schematic, the Media Panel and the viewports. The hotkey opens the gate of the view under the cursor. A view with no tabs set up shows a message offering to open Gate UI Setup.<br><br>
The gates work with installed Python scripts and Flame hotkeys (keyboard shortcuts). The Batch schematic gate can use the Batch right-click actions of the installed scripts, the Action and GMask Tracer schematic gates their Action right-click actions, and the Media Panel gate their Media Panel right-click actions. No scripts are available for the viewport gate. Flame hotkeys can be used in every view.<br><br>
A gate has four to eight tabs. Each tab runs a right-click menu action of another installed script by reference: the script's own action is called, none of its code is copied here. A blank tab only closes the gate. In the Batch schematic gate, when nothing is selected and the action adds one node, the node is placed where the gate was opened.<br><br>
Until the tabs are set up, the top tab of the Batch Schematic gate opens the Gate UI Setup window and the other three are blank. The gates of the other views start with four blank tabs. The Gate UI Setup tab can be replaced with any other action, or put on another tab: it is in the action list of every view in the Gate UI Setup window under GateUI.

## Note

MacOS and Linux work differently. On macOS the GateUI can tell which view the cursor is over, so each view has its own gate. The method used for this on macOS doesn't work on Linux, so on Linux only the Batch Schematic gate is available and it opens anywhere in the Batch tab. On Linux some scripts and hotkeys may not work unless the gate is opened over the Batch schematic. Intel Macs work the same way as Linux.

## URL

https://logik-portal.com/scripts/gate_ui

## Menus

Script Setup:

- Flame Main Menu → Logik → Logik Portal Script Setup → Gate UI Setup

## Installation

Copy script folder into /opt/Autodesk/shared/python

---

# User Guide

<!-- user-guide: v1.1.0 12.06.26 -->

## Contents

- [Quick Start](#quick-start)
- [Requirements](#requirements)
- [macOS and Linux](#macos-and-linux)
- [Gate UI Setup Window](#gate-ui-setup-window)
- [Flame Hotkey](#flame-hotkey)
- [Edit Hotkey Window](#edit-hotkey-window)

## Quick Start

GateUI is a pop-up menu for Batch. Each view in the Batch tab (Batch schematic, Action schematic, GMask Tracer schematic, Media Panel, viewports) can have its own gate. Each tab runs a script's right-click action or a Flame keyboard shortcut.

![An example gate with six tabs: Add MUX at the top, then clockwise Add GMask Tracer Node, Refresh Python Hooks, Save Current Batch Group, Reveal Clip in Finder and Neat Denoise Selected Clips](assets/readme_images/gate.png)

1. In the Batch tab, put the cursor over a view and press the hotkey (**Alt-`** by default). The gate of that view opens with the cursor at its center. If none of its tabs are set up, a message asks whether to open Gate UI Setup on that view.
2. Move the cursor from the center out through a tab to run it.
3. To close without running a tab, press **Escape** or click anywhere.

![The gate with the cursor moving toward the top tab: the Add MUX tab is brighter and its ring arc is yellow](assets/readme_images/gate_swipe.png)

The gates only open in the Batch tab. Over other areas, such as the Batch node bin, the hotkey does what it does in Flame (an open gate still closes on it anywhere). On Linux this is different, see [macOS and Linux](#macos-and-linux).

## Requirements

- Flame 2027 or newer.

## macOS and Linux

On macOS GateUI can tell which view the cursor is over. The method it uses doesn't work on Linux.

| | macOS | Linux |
| --- | --- | --- |
| Gates | One for each view: Batch schematic, Action schematic, GMask Tracer schematic, Media Panel, viewports | Batch Schematic gate only |
| Where the hotkey opens a gate | Over a view in the Batch tab; the gate of that view opens | Anywhere in the Batch tab |
| Over other areas of the Batch tab, such as the node bin | The hotkey does what it does in Flame | The Batch Schematic gate opens |
| A view with no tabs set up | A message offers to open Gate UI Setup | The same, for the Batch Schematic gate |
| **Gate UI View** menu in Gate UI Setup | Lists all five views | Lists only **Batch Schematic** |

- On Linux some scripts and hotkeys may not work unless the gate is opened over the Batch schematic.
- Intel Macs work the same way as Linux.

## Gate UI Setup Window

**Flame Main Menu → Logik → Logik Portal Script Setup → Gate UI Setup**. Sets what each tab runs.

![Gate UI Setup window with numbered parts](assets/readme_images/setup_window_numbered.png)

| # | Part | What it does |
| --- | --- | --- |
| 1 | **Available Actions** | **Flame → Flame Hotkey** at the top, then the right-click actions of your installed scripts that work in the view shown. Drag one onto a tab. |
| 2 | **Gate UI View** | The view whose gate is shown and set up: **Batch Schematic**, **Action Schematic**, **GMask Schematic**, **Media Panel** or **Viewport**. |
| 3 | Gate picture | Drop actions on its tabs or between them, drag a tab onto another tab or between two tabs, click a tab to select it. |
| 4 | **Tab Name** | The name shown on the selected tab. |
| 5 | **Tab Action** | What the selected tab runs. |
| 6 | **Gate UI Hotkey** | The hotkey that opens the gate. |
| 7 | **Edit Hotkey** | Opens the [Edit Hotkey Window](#edit-hotkey-window). |
| 8 | **UI Scale** | Size of the gate, from 0.1 to 2.0 (1.0 by default). Drag left or right, or click to type a value. The text and the ring lines stay the same size. Saved with **Save**. |
| 9 | **Clear Tab** | Empties the selected tab. A blank tab only closes the gate. |
| 10 | **Add Tab** | Adds a blank tab after the selected tab, or at the end when no tab is selected. Greyed out when the gate already has eight. |
| 11 | **Remove Tab** | Removes the selected tab. Asks first if it has a name or an action. Greyed out with no tab selected or only four tabs. |
| 12 | **Help** | Opens this guide. |
| 13 | **Cancel** | Closes the window without saving the tabs. |
| 14 | **Save** | Saves the tabs and closes the window. |

- Each view in **Gate UI View** has its own tabs, and all of them start blank except the Batch Schematic's **Gate UI Setup** tab.
- **Available Actions** changes with the view: Batch right-click actions for the Batch schematic, Action right-click actions for the Action and GMask schematics, Media Panel right-click actions for the Media Panel, and only **Flame Hotkey** and **Gate UI Setup** for viewports.
- Changes to every view are kept until **Save**. The window opens on the view it was last showing.
- On Linux only **Batch Schematic** is listed, see [macOS and Linux](#macos-and-linux).
- Dropping an action on a tab that already has one asks before replacing it.
- The gate has four to eight tabs. The tabs get bigger or smaller as tabs are added or removed.
- Dropping an action between two tabs adds a new tab there with the action, up to eight tabs.
- Right-click a tab for **Rename Tab**, **Delete Tab** and **Add New Tab**. Right-click between two tabs to add a new tab there.
- Dragging a tab between two tabs moves it there. Dragging it onto a blank tab moves what is on it.
- Dragging a tab onto a tab that has something on it shows a menu: **Swap** trades the two tabs' places, **Replace** asks first, then puts the dragged tab on that tab and leaves the dragged tab blank.
- To put the **Gate UI Setup** tab back, drag it from the **GateUI** group.

## Flame Hotkey

Runs a Flame keyboard shortcut from a tab.

1. Drag **Flame Hotkey** (under **Flame**, the first group in **Available Actions**) onto a tab.
2. Type the shortcut's name exactly as its **Description** is shown in Flame's Keyboard Shortcut editor, for example `Import...`.

- The name is checked against Flame's shortcut list. A name that isn't found adds nothing, and so does **Cancel**.
- Only Flame's own built-in shortcuts can be used, not the Python script actions the Keyboard Shortcut editor also lists.
- Some shortcuts only work in certain places, so a valid one can still be refused when swiped.
- If Flame's shortcut list can't be read, the name is used without checking and a warning is printed.

## Edit Hotkey Window

Opens from **Edit Hotkey**. Press the new key combination anywhere in the window, then click **Save**.

![Edit Hotkey window: an instruction, the field showing the hotkey, and Clear Hotkey, Cancel and Save buttons](assets/readme_images/edit_hotkey_window.png)

- The combination must include Shift, Control, Alt or Command.
- **Clear Hotkey**, Backspace or Delete empties the field. **Save** can't be used until a new combination is pressed.
- **Save** here saves the hotkey at once and it works straight away. **Cancel** in Gate UI Setup does not undo it.
- In the Batch tab, over the views that have a gate, that combination then opens the gate instead of doing what Flame used it for.

## Updates

### v1.1.0 [12.06.26]
- Updated to PyFlameLib v5.6.1.
- A separate gate can be set up for the Batch schematic, Action schematic, GMask schematic, Media Panel and viewports, chosen with the Gate UI View menu in Gate UI Setup. The gate for the view under the cursor opens. (MacOS Only)
- The gate can have any number of tabs from four to eight.
- Add Tab and Remove Tab buttons in Gate UI Setup add or remove one tab at a time.
- Right-click a tab in Gate UI Setup to rename it, delete it or add a new tab, or right-click between two tabs to add a tab there.
- Drag a tab between two tabs to move it there, or drag an action between two tabs to add a new tab with it.
- Dropping a tab on a tab that has something on it shows a Replace / Swap menu.

### v1.0.0 [11.24.26]
- Initial release.
