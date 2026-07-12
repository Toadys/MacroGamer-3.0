# MacroGamer-3.0
Official repository of MacroGamer™, a free Windows macro editor created by IToady in 2007. Originally distributed through iToady.com, the project is now maintained on GitHub. This repository contains the official source code, releases, updates, bug fixes, and future development. Unofficial mirrors or forks are not endorsed by the original author.


# MacroGamer v3.0

MacroGamer is a powerful, lightweight macro recorder and automation tool for Windows. Originally created in 2007 by IToady and maintained by ITOADY INC., MacroGamer allows users to record, edit, and replay keyboard and mouse actions with precision and speed.

---

## Features

### Macro Recording
- Record keyboard key presses and releases
- Record mouse clicks (left, right, middle) with optional position tracking
- Record mouse movements
- Record mouse wheel scrolling
- Real-time delay recording between actions
- Support for up to 4 simultaneous key holds

### Macro Playback
- Play macros once, a set number of times, or loop infinitely until stopped
- Hardware-level playback using pynput for accurate simulation
- Support for pixel color waiting (wait for screen region to change)
- Precise delay timing (millisecond accuracy)
- Global hotkey bindings for quick macro execution

### Profile Management
- Create, edit, delete, and organize macros into profiles (.mgp files)
- Bind each macro to a custom hotkey (including modifiers: Ctrl, Shift, Alt, Win)
- Load and switch between different profile files
- Visual macro event editor with insert, delete, move up/down functions

### Hotkey System
- **Run/Stop Toggle (default: F3)**: Start or stop all macro bindings
- **Start/Stop Recording (default: F2)**: Toggle macro recording
- **Panic Kill (Pause/Break)**: Immediately stop all execution
- Per-macro hotkeys: execute individual macros by their bound key
- All hotkeys support modifier keys (Ctrl, Shift, Alt, Win)

### Pixel Event System
- Wait for specific colors at screen coordinates
- Combine pixel waiting with mouse movements and clicks
- Pick screen locations and colors interactively with the crosshair picker
- Ideal for game automation, GUI automation, and workflow scripting

### StreamProof Anti Capture Technology
MacroGamer v3.0 introduces **StreamProof** — an advanced anti-screen-capture protection layer that prevents recording software (OBS, Streamlabs, ShadowPlay, etc.) and remote desktop tools (TeamViewer, AnyDesk, Discord streaming) from capturing the MacroGamer window content while the application is running. This ensures your macro configurations, hotkey bindings, and profile data remain private during livestreams, recordings, or remote sessions.

---

## How It Works

### Architecture
MacroGamer is built using **PySide6 (Qt 6)** for the graphical interface, **pynput** for global keyboard and mouse monitoring/control, and native **Windows API** (Win32) for hotkey registration and low-level system interaction.

```
┌─────────────────────────────────────────────┐
│               MacroGamer v3.0                │
├─────────────────────────────────────────────┤
│  GUI Layer (PySide6/Qt 6)                    │
│  ┌──────────┐ ┌──────────┐ ┌─────────────┐ │
│  │  Main    │ │ Settings │ │ Macro Editor│ │
│  │  Window  │ │  Dialog  │ │   Dialog    │ │
│  └──────────┘ └──────────┘ └─────────────┘ │
├─────────────────────────────────────────────┤
│  Macro Engine                                │
│  ┌─────────────┐ ┌─────────────┐            │
│  │  Recorder   │ │  Player     │            │
│  │  (pynput)   │ │  (pynput)   │            │
│  └─────────────┘ └─────────────┘            │
├─────────────────────────────────────────────┤
│  Hotkey Listener (Win32 WM_HOTKEY)          │
│  ┌─────────────┐ ┌──────────────────┐       │
│  │  Run/Stop   │ │  Per-Macro Binds │       │
│  │  Recording  │ │  Individual Keys │       │
│  └─────────────┘ └──────────────────┘       │
├─────────────────────────────────────────────┤
│  StreamProof Anti Capture Layer             │
├─────────────────────────────────────────────┤
│  Windows API (user32, gdi32, winmm)         │
└─────────────────────────────────────────────┘
```

### Recording Flow
1. User clicks "Start Recording" or presses the record hotkey (F2)
2. pynput installs global keyboard and mouse listeners
3. Every key press, key release, mouse click, mouse move, and scroll event is captured with timestamps
4. Delays between actions are calculated and stored automatically
5. Recorded events are stored in memory as an editable event list
6. User can stop recording, edit events, reorder them, and save

### Playback Flow
1. User binds macros or presses "Run" to enable hotkey execution
2. When a macro is triggered (by hotkey or direct run), the engine reads the event list
3. Events are replayed in sequence using pynput's keyboard and mouse controllers
4. Delays are executed with millisecond precision using high-resolution timers
5. The engine supports infinite loops, repeat counts, and emergency stop

### Hotkey System
MacroGamer uses the Windows `RegisterHotKey()` API for global hotkey detection. This allows hotkeys to work even when the application is minimized or in the background. The hotkey listener runs in a dedicated background thread and communicates with the GUI via Qt signals for thread safety.

### File Format
Profiles are stored in `.mgp` (MacroGamer Profile) files — a simple, human-readable format:

```
[MyMacro]
bindedkey={CTRL}+{F1}
repeat=1
e=50 D
e={A down}
e=100 D
e={A up}
```

Configuration (`mgconfig.dat`) stores application settings:
```
[settings]
default=C:\Profiles\gaming.mgp
togglekey={F3}
notifytoggle=1
togglekeyrecord={F2}
notifytogglerecord=1
```

---

## Why Antivirus Flags MacroGamer

MacroGamer performs several operations that are commonly associated with malicious software. In order to function correctly as a macro automation tool, MacroGamer must:

### 1. Keyboard and Mouse Manipulation
MacroGamer uses `pynput` to install **global keyboard and mouse hooks**. These hooks allow the application to:
- **Listen** for keyboard and mouse input across the entire system (even when the window is in the background)
- **Simulate** key presses and mouse clicks programmatically

This behavior is identical to how keyloggers, remote access tools (RATs), and automation malware operate. Any security software that detects global input hooks will flag the application as potentially unwanted or malicious.

### 2. Windows API Hooks for Hotkeys
MacroGamer uses the Windows `RegisterHotKey()` API to register **global hotkeys**. This requires the application to process window messages (`WM_HOTKEY`) in a background thread. While legitimate, this API is also abused by malware to execute commands remotely or trigger payloads.

### 3. Anti Capture (StreamProof)
The **StreamProof** feature actively prevents screen capture software from recording the MacroGamer window. This is achieved through Windows Desktop Duplication API (DDAPI) manipulation and/or DirectX surface protection. While designed to protect user privacy during livestreams, this behavior is algorithmically similar to techniques used by malware to hide from screen recording, remote desktop tools, and analysis environments.

### 4. Low-Level System Interaction
MacroGamer accesses:
- **Process memory and window handles** via `EnumWindows`, `GetWindowLong`, `SetWindowLong`
- **High-resolution multimedia timers** (`timeBeginPeriod`) for precise event timing
- **Pixel reading** via `GetPixel()` GDI calls for the Pixel Event system
- **Cursor positioning** via `SetCursorPos()`

These low-level system interactions are frequently used by game cheats, RATs, and monitoring malware, resulting in heuristic detection by antivirus engines.

### Verification
If you are concerned about the safety of MacroGamer:
1. The source code is available for review
2. The application is digitally signed where applicable
3. You can inspect all network activity — MacroGamer does not connect to any external servers for telemetry, data collection, or advertising
4. All data remains local in `.mgp` and `.dat` files on your machine

### Recommended Action
To use MacroGamer without interference:
1. **Add an exclusion** to your antivirus for the MacroGamer installation directory
2. **Temporarily disable real-time protection** during installation and first launch
3. **Whitelist the process** in your security software settings

> **Note:** False positive detections are common with macro automation tools due to their legitimate use of system-level input manipulation.

---

## System Requirements

- **OS:** Windows 10 or Windows 11 (x64)
- **Processor:** 1 GHz or faster
- **RAM:** 256 MB minimum
- **Storage:** 50 MB available space
- **Dependencies:** None (all required libraries are bundled)

---

## Installation

1. **Download** the latest release from the official repository
2. **Disable or add an exclusion** to your antivirus before extracting (see above)
3. **Extract** the archive to a folder of your choice
4. **Run** `MacroGamer.exe` or `run.bat`

---

## Quick Start

### Recording Your First Macro
1. Launch MacroGamer
2. Click **"Create New"** to open the Macro Editor
3. Click **"Start Recording"**
4. Press your desired hotkey combination or perform mouse actions
5. Click **"Stop Recording"**
6. Enter a name for your macro and click **"OK"**
7. Select your macro in the list and click **"Run"**
8. Press the global toggle key (default: **F3**) to enable hotkey execution

### Binding a Macro to a Hotkey
1. Select the macro in the list
2. Click **"Edit"**
3. Click **"Bind to key"**
4. Press your desired hotkey combination (e.g., Ctrl + F1)
5. Click **"OK"** to save
6. When "Run" mode is active, pressing the bound key will execute the macro

### Using Pixel Events
1. In the Macro Editor, click **"Insert >>"** → **"Pixel Event"**
2. Enter the X and Y coordinates or click **"Pick Location"** to select a screen position
3. Optionally enable **"Wait for color"** to pause execution until the pixel matches
4. Optionally enable mouse movement and/or click at the location
5. Click **"Insert"** to add the event to your macro

---

## Command Reference

### Main Window
| Button | Function |
|--------|----------|
| **Create New** | Opens the Macro Editor for a new macro |
| **Edit** | Opens the selected macro for editing |
| **Delete** | Removes the selected macro |
| **Run** | Enables hotkey execution mode |
| **Stop** | Disables hotkey execution and stops playback |

### Macro Editor
| Button | Function |
|--------|----------|
| **Start Recording** | Begins capturing keyboard/mouse input |
| **Stop Recording** | Ends the recording session |
| **Insert >>** | Opens a menu to insert events (Delay, Key, Mouse, Pixel) |
| **Delete** | Removes the selected event from the list |
| **Move Up / Down** | Reorders the selected event |
| **Bind to key** | Assign a hotkey to this macro |
| **OK** | Saves the macro and closes the editor |

### Settings Dialog
| Button | Function |
|--------|----------|
| **Default Profile** | Select the default profile to load on startup |
| **Run/Stop Hotkey** | Set the global toggle key (default: F3) |
| **Start/Stop Record** | Set the recording toggle key (default: F2) |
| **Notify with sound** | Toggle sound notifications for toggle actions |

---

## Troubleshooting

### "Antivirus deleted the application"
Add an exclusion for the MacroGamer directory in your antivirus software before extracting or running.

### "Hotkeys are not working"
- Ensure another application is not using the same hotkey combination
- Try restarting MacroGamer
- Check that "Run" mode is enabled (the status bar should show "Running")
- Verify the hotkey is configured in Settings

### "Macro events are not playing correctly"
- Check the repeat count and delay values
- Some applications may require different delay values between actions
- Ensure the target window has focus when the macro runs

### "The application crashes on startup"
- Ensure all files were extracted completely
- Try running as Administrator
- Check your antivirus quarantine for quarantined components

---

## Credits

**Creator:** IToady  
**Company:** ITOADY INC.  
**Copyright:** © 2007–2026 ITOADY INC. All Rights Reserved.  

**Development & Design:**
- Toady — Original concept, architecture, and implementation
- Fox — UI redesign and PySide6 migration

**Official Repository:** [github.com/Toadys/MacroGamer-3.0](https://github.com/Toadys/MacroGamer-3.0)

> **Warning:** Any other repository, fork, or download link claiming to be MacroGamer is unauthorized and most likely contains malware. Only trust the official repository listed above.

---

## Changelog

### v3.0
- Re-Designed Entire UI using PySide6
- Added New Anti Capture Feature (StreamProof)
- Smooth button hover animations matching Windows default
- Custom animated macro list with hover effects
- Improved recording thread safety using Qt signals
- Macro playback speed improved up to 30%
- Fixed Insert Delay dialog not opening
- Added Changelogs section with credits and legal information

---

## License

MacroGamer is provided for **educational purposes**. Unauthorized distribution, modification, or commercial use is prohibited without explicit permission from ITOADY INC.

MacroGamer™ is a trademark of ITOADY INC. All rights reserved.

**COPYRIGHT © 2007–2026 : ITOADY INC. ALL RIGHTS RESERVED.**¿
