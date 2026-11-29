=====================================================================
  AriaBot v8.3 — User Guide
  Developed by SMaSeR · 2026
=====================================================================


WHAT IS ARIABOT?
─────────────────
AriaBot is an automation assistant designed specifically for
La Prisión. It allows you to record and replay action sequences,
perform autoclicking, and access in-game guides and maps without
leaving the screen.

AriaBot's general tools do not require La Prisión to be installed or running. Standard Auto-turn scans the visible client area of the active window; Betrayal and Multi-window are intended for Prison Legacy. Press F12 before switching tasks to stop automation.


RECOMMENDATIONS BEFORE YOU START
──────────────────────────────────
► For Multi-window, use windowed clients and keep the active client
  visible. Avoid other applications covering the icons. Coordinate-based
  sequences require consistent window geometry.

► If you leave the bot running unattended, IGNORE the in-game chat.
  Messages from other players can move the mouse or keyboard out of
  position and desync your sequences.

► Run AriaBot as Administrator (the installer does this automatically).
  If hotkeys are not responding, check that you have admin privileges.


INSTALLATION
─────────────
1. Run AriaBot_Setup.exe and follow the wizard.
2. Choose the installation folder (default is Program Files).
3. Optional: create a shortcut on the Desktop and/or Start Menu.
4. When finished you can launch the program directly from the installer.

The program automatically creates the following in its installation folder:
  · Secuencias.json  → your recorded sequences
  · hotkeys.json     → your hotkey configuration
  · settings.json    → your language setting
  · templates\       → images captured for sequence verification
  · changelog.txt    → change history (downloaded on update)
  · _update.bat      → temporary file that appears and disappears
                       during automatic updates (normal, do not delete)


MAIN INTERFACE
───────────────
The window is split into two areas:

  LEFT PANEL (sidebar)
  · Real-time status of each active function.
  · Hotkey legend showing configured keys.
  · Quick access to Flags, Guide and Map.
  · ⚙ Options button to configure hotkeys and language.

  RIGHT PANEL
  · General configuration (autoclick interval, mouse speed,
    one loop mode, recording).
  · Saved images → template management for image recognition.
  · Step sequences → record, edit and run macros.
  · Real-time log → record of all program actions.


FEATURES
─────────

1. RUN / STOP SEQUENCE (F3 by default)
   Starts the active sequence with its hotkey and stops it when pressed
   again. The key can be changed in Options and the main button always
   shows the currently assigned hotkey.

2. CONTINUOUS AUTOCLICK (F5 by default)
   Performs continuous clicks while active. Configure the interval
   in the "Autoclick Interval (s)" field in the top panel.
   Press the key again to stop.

   LOCK MOUSE DURING AUTOCLICK:
   Enable the "Lock mouse during Autoclick" checkbox in the status
   panel to fix the cursor at the recorded position while autoclick
   is running. Useful when other system actions might move the pointer.

3. SEQUENCE RECORDING (F7 by default)
   · Press F7 to start recording.
   · Perform the actions you want to automate (clicks, keys,
     waits, mouse movements).
   · Press F7 again to stop recording.
   · The sequence is saved and ready to run.
   · You can have multiple sequences and switch between them
     using the dropdown at the top.
   · Each step can be edited: change the wait time, assign a
     verification image, reorder or delete steps.
   · You can add static pauses between steps using the
     "Add Static Pause" button next to the run button.

4. IMAGE CAPTURE (F8 by default)
   Select a region of the screen to save as a template.
   These images are used as verification conditions in sequence
   steps: the bot checks that the image is on screen before
   executing that step. If not detected, it can retry or skip
   the step depending on configuration.
   · Press Escape to cancel the capture without selecting anything.
   · Use F8 to create templates from the screen.

5. FLAGS (F9 by default)
   Opens the integrated Flag Generator. It now includes the original
   in-game icons and emoticons, RGB colours, gradients and effects,
   visual editing and quick loading of a flag with a double-click.

6. THE PRISON GUIDE (F10 by default)
   Opens the complete in-game guide directly inside AriaBot,
   without needing to switch windows. Includes categories for
   Ammo, Cooking, Chemistry, Jewellery, Skills, Clothing,
   Mechanics, Sewing, Carlito-Armor and Levelling Up.
   Credits: www.gentelaprision.es

7. THE PRISON MAP (F11 by default)
   F11 opens Main map directly. Old map retains the classic viewer,
   legend, room search and coordinates in the second tab.
   · Search rooms, enemies, NPCs or items; live, accent-insensitive search
     and optional enemy level limits are available.
   · Select a result or a room on the map to view its details.
   · Wheel or +/−: zoom; drag: pan; Fit: show the whole map.
   · Set a room as Start, select another and Plot route. Unconfirmed
     links are excluded by default. Clear route removes the route.
   · Community data: routes do not guarantee access and item associations
     do not guarantee loot. See Data and credits.
   Old map credits: www.gentelaprision.es

8. STOP ALL (F12 by default)
   Immediately stops all active automation, including Auto-turn. Emergency button.


AUTO-TURN, BETRAYAL AND MULTI-WINDOW
────────────────────────────────────
Auto-turn (Ctrl+R by default)
· Tick Auto-turn or use its hotkey to start monitoring. With Betrayal
  and Multi-window off, it detects ATTACK in the active window, waits
  0.30 s and sends Ctrl+R; repeats every 6 s while the icon remains
  visible. Changing focus resets the wait. No external PNG is needed.
· Betrayal: enable alongside Auto-turn in Prison Legacy. ATTACK + OFF
  in the same capture sends Ctrl+T (pass turn). ATTACK + ON, or ATTACK
  without OFF, sends Ctrl+R. OFF or ON alone cannot trigger an action.
  With Multi-window off, the normal timing is retained.
· Multi-window: enable alongside Auto-turn; Betrayal is optional.
  Manually bring the client whose turn it is to the foreground.
  A valid detection triggers the action without the initial 0.30 s
  delay. After successful input emission, wait 2 s and switch to the
  next available client. No switch after 6 s of waiting or failed input.
· Stun: in Multi-window only, as the first action of each client visit,
  the stun icon takes priority over ATTACK and Betrayal and sends
  Ctrl+T even without ATTACK. It cannot trigger a second action in the
  same visit; rejected input does not consume the first action.
· The out-of-combat masks suspend rotation and override all actions.
  Checkboxes remain enabled; a new valid detection resumes rotation
  once the masks are no longer visible.
· Current limitation: covered or background clients are not scanned.
  If the active character has no turn, manually select the one that
  does. There is no automatic timeout switch.
· The physical Ctrl+R hotkey (default) disables all three options if
  Auto-turn is active; starting it again by hotkey arms Auto-turn only.
  AriaBot-generated input does not toggle these options. F12 stops
  automation. Input receipt by the game is not guaranteed.



GENERAL CONFIGURATION
──────────────────────
The top right panel contains these controls:

  AUTOCLICK INTERVAL (s)
  Type the number of seconds between each autoclick directly in the
  field. Applied in real time without restarting.

  MOUSE MOVEMENT SPEED IN SEQUENCES
  Slider that controls how fast the mouse moves during sequence
  execution. Centred by default (standard speed). Move left for
  slower, right for faster.

  SEQUENCE ONE LOOP
  If checked, the active sequence will run one complete cycle and
  stop automatically when finished. If unchecked, the sequence
  repeats in a continuous loop until stopped manually.

  EXACT USER TIMING
  Enable before recording to preserve the original time between actions.
  It does not start a sequence or change previously recorded timings.


CONFIGURE HOTKEYS (⚙ Options)
───────────────────────────────
You can change any hotkey to the combination you prefer:

1. Click the ⚙ Options button in the left panel.
2. Click the button for the action you want to change.
3. Press the desired key or combination (Ctrl+J, Alt+F, F2, etc.).
4. If there is a conflict with another action the program will warn you.
5. Click "Save and Apply" — changes take effect immediately.
6. "Restore Defaults" resets everything back to F3, F5, F7–F12, Ctrl+R.

Configured keys are saved in hotkeys.json and loaded automatically
every time you start the program.

Keys generated by AriaBot do not trigger its own hotkeys except emergency
stop. During recording, its own hotkeys are excluded; the game Ctrl+R
can be recorded.


CHANGE LANGUAGE (⚙ Options)
─────────────────────────────
AriaBot is available in Spanish, English, French, Italian, German and Russian.
To change the language:

1. Click the ⚙ Options button in the left panel.
2. In the LANGUAGE / IDIOMA section, select ES, EN, FR, IT, DE or RU.
3. Click "Save and Apply".
4. A notice will appear indicating that a restart is required.
5. Click "Restart Now" to apply the change immediately,
   or "Restart Later" to do so on the next launch.

The chosen language is saved in settings.json and applied
automatically every time you start the program.


TECHNICAL SUPPORT
──────────────────
AriaBot includes a built-in contact form accessible from the
"Technical Support" button at the bottom of the left panel.
Fill in your name, email and a description of the problem and
the message will be sent directly to the developer.


CLOUD PLATFORM
───────────────
AriaBot includes integration with a server to share and download
sequences with other players:

· Publish Sequence → uploads the active sequence to the server so
  other players can download it.
· Browse Repository → downloads sequences published by other users
  and imports them directly into your collection.


SEQUENCES — ADVANCED USE
──────────────────────────
· You can create as many sequences as you need with the "+" button.
· Each sequence is saved automatically when the program closes.
· Steps support: left click, right click, double click, key press,
  text input and timed waits.
· Assigning an image to a step makes the bot verify that the image
  is visible on screen before executing it.
· Sequences can be run in a continuous loop or a single cycle by
  enabling the Sequence one loop option.
· You can add static pauses between steps using the button next to
  the run button.
· To add an image, use F8 capture.


FILES AND FOLDERS CREATED
───────────────────────────
All files are created in the same folder as the .exe:

  Secuencias.json   → recorded sequences (backup recommended)
  hotkeys.json      → hotkey configuration
  settings.json     → language configuration
  templates\        → captured images for sequence verification
  Mapa.png          → map image (updated automatically)
  changelog.txt     → created/updated when an update is received
  readme.txt        → Spanish guide (updated automatically)
  readmeENG.txt     → this guide (updated automatically)
  _update.bat       → temporary file during updates (self-deletes)
  AriaBot_new.exe       → temporary file during update download
                      (becomes AriaBot.exe when complete)
  _updates\        → previous EXE backups and repair status


AUTOMATIC UPDATES
─────────────────
AriaBot checks for updates on startup. Accept the prompt to download,
install and restart. On the first launch it restores official resources
(map, manuals, changelog, icon and OCR). Sequences, templates, hotkeys,
preferences and the uninstaller are preserved. The previous EXE backup
is stored in _updates. If repair fails, check the log and reopen AriaBot.


CREDITS
────────
Game guides and resources provided by:
  www.gentelaprision.es
  — The Spanish reference for everything related to La Prisión.

=====================================================================
