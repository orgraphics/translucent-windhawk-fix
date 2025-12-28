# Translucent Windhawk Fix

A targeted solution for translucent window effects in Windows that prevents visual glitches in other applications.

## Overview

This Windhawk mod exclusively targets Windows system components to provide translucent effects without the rendering artifacts typical of other mods, such as black boxes or disappearing text in Microsoft Office; however, it requires the uninstallation of @Undisputed00x's "Translucent Windows" to ensure compatibility and stability.

### Affected Applications

This mod **only** applies translucent effects to:
- `explorer.exe` (File Explorer)
- `StartMenuExperienceHost.exe` (Start Menu)
- `SearchHost.exe` (Windows Search)

All other applications remain unaffected, ensuring normal functionality across your system.

## Installation

### Prerequisites
- [Windhawk](https://windhawk.net/) must be installed on your system

### Steps

1. **Open Windhawk**
   - Launch the Windhawk application
   - Navigate to the home menu

2. **Create New Mod**
   - Click **"Create a new mod"** in the bottom right corner

3. **Add the Code**
   - Open the `windhawk-tran-swin-fix.txt` file
   - Copy all the code
   - Replace the entire contents of the `mod.wh.cpp` editor window by pasting the new code over the existing text. 

4. **Compile and Activate**
   - Click **"Compile mod"**
   - Click **"Exit editing mode"**
   - Enable the mod in your Windhawk mod list

5. **Enjoy!**
   - Your translucent effects are now active without breaking other applications

## Troubleshooting

If you experience any issues:
- Verify the mod is enabled in the Windhawk mod list
- Try restarting Windows Explorer (or reboot your system)

## License

This project is provided as-is for personal use.

---

**Note:** This mod specifically targets Windows system processes.
