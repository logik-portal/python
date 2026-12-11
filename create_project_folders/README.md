# Create Project Folders

**Script Version:** 2.1.0  
**Flame Version:** 2025.2  
**Written by:** Michael Vaglienty  
**Creation Date:** 09.22.21  
**Update Date:** 12.11.26  

**License:** MIT License (MIT) - see LICENSE file for details

**Script Type:** Flame Startup / Flame Main Menu

## Description

Creates a project file system folder structure and/or media panel library/folder structure when Flame starts and when a project is loaded.
Each project is offered once each time it's loaded, even if Flame runs both start-up hooks.<br><br>Folder structures are saved as templates. Each template has its own Projects Path, file system folders and media panel libraries/folders,
and its own settings for creating them (Create Folders, Create Lib/Folders) and for deleting the project's Default Library (Delete Default Lib).

## URL

https://logik-portal.com/scripts/create_project_folders

## Menus

- Flame Main Menu → Logik → Logik Portal Script Setup → Create Project Folders Setup
- Runs on its own when Flame starts and when a project is loaded

## Installation

Copy script into /opt/Autodesk/shared/python/create_project_folders

---

# User Guide

<!-- user-guide: v2.1.0 12.11.26 -->

## Contents

- [Quick Start](#quick-start)
- [Requirements](#requirements)
- [Setup Window](#setup-window)
- [Create Project Folders Window](#create-project-folders-window)
- [Marked Projects](#marked-projects)

## Quick Start

Create Project Folders makes the same folders on disk and libraries/folders in the Media Panel for every new project. The folders are saved as **templates**.

1. Open **Flame Main Menu → Logik → Logik Portal Script Setup → Create Project Folders Setup**.
2. Set the **File System Project Path**, for example `/Volumes/projects/<ProjectName>`.
3. Build the file system and media panel trees.
4. Turn on **Create Folders** and/or **Create Lib/Folders**, then click **Save**.
5. When Flame starts or a project is loaded, a window offers to create the folders. Click **Create**.

The first time Flame starts with the script installed, it asks once whether to set up a template now.

## Requirements

- Flame 2025.2 or newer.

## Setup Window

![Create Project Folders Setup window with numbered parts](assets/readme_images/setup_window_numbered.png)

| # | Part | What it does |
| --- | --- | --- |
| 1 | **Template** | Picks the template to edit. |
| 2-5 | **New / Rename / Duplicate / Delete** | Manage templates. New starts with the default settings. Duplicate copies the template shown. |
| 6 | **Delete Default Lib** | Deletes the project's `Default Library` after this template's libraries are made. Kept if the template has its own `Default Library`. |
| 7 | **Create Lib/Folders** | Offer this template's media panel libraries/folders when a project loads. |
| 8-10 | **Add / Delete / Sort** | Add, delete or sort media panel libraries and folders. Select **Workspace** to add a library. |
| 11 | **Manually Create** | Creates the media panel libraries/folders in the current project now. |
| 12 | Media panel tree | Items under **Workspace** are libraries. Items under a library are folders. Double-click to rename. |
| 13 | File system tree | Folders made inside the project folder. Double-click to rename. |
| 14 | **Create Folders** | Offer this template's file system folders when a project loads. |
| 15-17 | **Add / Delete / Sort** | Add, delete or sort file system folders. |
| 18 | **Manually Create** | Creates the file system folders for the current project now. |
| 19 | **File System Project Path** | Path of the project folder. The last folder in the path is the project folder. |
| 20 | **Browse** | Picks a folder. Replaces the whole path. |
| 21 | **Add Token** | Adds a token to the path. |
| 22 | **Help** | Opens this guide. |
| 23 | **Cancel** | Closes the window without saving. |
| 24 | **Save** | Saves all templates. If a Create button is on, asks whether to create folders for the current project now. |

- **Right-click menus:** right-click an item in either tree to add, delete or sort. Right-click **Workspace** to add a library, a library or folder to add a folder. **Sort** in the menu only sorts the items directly inside the item you clicked. The **Sort** buttons sort the whole tree.
- **Tokens** work in the path and in library/folder names: `<ProjectName>`, `<ProjectNickName>`, `<UserName>`, `<UserNickName>`, `<YYYY>`, `<YY>`, `<MM>`, `<DD>`, `<Hour>`, `<Minute>`, `<AMPM>`, `<ampm>`. If a token is empty (for example a project with no nickname), an error is shown and that part isn't created.
- Nothing is saved until **Save**. **Manually Create** saves first.

## Create Project Folders Window

Opens when Flame starts or a project is loaded, and after **Save** in Setup if you choose to create folders.

![Create Project Folders window with numbered parts](assets/readme_images/template_window_numbered.png)

| # | Part | What it does |
| --- | --- | --- |
| 1 | **Template** | Templates with **Create Folders** or **Create Lib/Folders** on. |
| 2 | **Projects Path** | The project folder that will be made, with tokens filled in. |
| 3 | **File System Folders** | Folders that will be made on disk. |
| 4 | **Media Panel Libraries/Folders** | Libraries and folders that will be made. |
| 5 | **Cancel** | Closes the window. If it opened on its own, the project is marked. |
| 6 | **Create** | Creates the folders and marks the project. |

- Only the trees turned on for the template are shown.
- A note under the trees says when the `Default Library` will be deleted.
- If the project folder or a library already exists, you can create just the missing folders, or cancel. Either way the project is marked.

## Marked Projects

After **Create**, **Manually Create**, or **Cancel** in a window that opened on its own, the project is marked and isn't offered again.

- Marked projects are kept by name in `config/config.json` (`ignore_projects`). Every workstation using the same script folder shares them.
- To offer a project again, remove its name from `ignore_projects`. Or just use **Manually Create** or **Save** in Setup.
- A window left open from an earlier project won't create anything in the new one.

## Updates

### v2.1.0 [12.11.26]
- Updated to PyFlameLib v5.6.1.
- Added right-click menus to the Setup window's folder trees to add, delete and sort libraries/folders. Sort only sorts the items directly inside the right-clicked item.
- Added a Help button to the Setup window. It opens the Create Project Folders guide (README.md) in its own window.
<br>

### v2.0.0 [11.09.26]
- Updated to PyFlameLib v5.5.3.
- Script now only works with Flame 2025.2+.
- A token in the file system path or a library/folder name that resolves to nothing (such as `<ProjectNickName>` with no project nickname) now shows an error and nothing is created, instead of creating folders in the wrong place.
- Cancelling Manually Create (media panel or file system) now also marks the project, the same as creating.
- Folders are now also offered when a project is loaded, not only when Flame starts. Each project is offered once per load, even if Flame runs both hooks. A template window left open from an earlier project stays open, but its Create and Cancel don't create or mark anything.
- Added a Delete Default Lib button to the Setup window.
- Each template now has its own Create Lib/Folders (media panel) and Create Folders (file system) settings, instead of one shared pair. Existing templates get the old shared settings. New resets them to off, Duplicate copies them.
- Added folder templates. Each template has its own Projects Path, file system folders and media panel libraries/folders. Templates are managed in the Setup window (New, Rename, Duplicate, Delete). An existing config's folders become the Default template.
- Added a window to pick the template when folders are created at start-up or from Setup (Save then Create). It shows the template's Projects Path and the folder trees that will be created.
- File system folders and media panel libraries are now always checked separately for existing folders. Existing libraries are checked without a confirmation first.
- When the project folder or a library already exists, there's a prompt to create only the missing folders, or cancel. Either way the project isn't asked about again.
- Manually Create (file system or media panel) now also marks the project, so it isn't asked about at the next start.
- File system folders that can't be created are now listed in one error message, instead of being reported as created.
- Projects path ending in / now creates folders in the right place. A path with no folder name or parent folder (such as /) shows an error.
- Add Lib/Folder with nothing selected shows a message instead of an error.
- Media panel Manually Create always asks for confirmation first, doesn't create libraries that already exist, and says what was created and added.
<br>

### v1.9.0 [01.03.25]
- Updated to PyFlameLib v4.0.0.
- Script now only works with Flame 2023.2+.
- Updated SCRIPT_PATH to use absolute path. Allows script to be installed in different locations.
<br>

### v1.8.0 [10.01.24]
- Updated to PyFlameLib v3.2.0.
- Updated UI to be more consistent with other scripts.
<br>

### v1.7.0 [01.21.24]
- Updates to UI/PySide.
<br>

### v1.6.0 [08.15.23]
- Updated to PyFlameLib v2.0.0.
- Updated script versioning to semantic versioning.
<br>

### v1.5 [02.04.23]
- Added check to make sure script is installed in the correct location.
<br>

### v1.4 [01.21.23]
- Moved setup menu for Flame 2023.2+ to: Flame Main Menu -> Logik -> Logik Portal Script Setup -> Create Project Folders Setup
- Updated config file loading/saving.
<br>

### v1.3 [06.06.22]
- Messages print to Flame message window - Flame 2023.1 and later
<br>

### v1.2 [03.28.22]
- Tokens for `<ProjectName>` and `<ProjectNickName>` can be entered into library and folder names
- Updated UI for Flame 2023
- Moved UI widgets to external file
- Imporved initial script setup
<br>

### v1.1 [11.03.21]
- Added ability to create media panel libraries and folders on project start up
- Added buttons to manually create file system/media panel folders
- Added buttons to enable/diable creation of either file systems folders or media panel folders
- Setup will now open first time Flame is started after script is installed
