# Getting Started

This guide will help you install and run BlueBuzzah Updater for the first time.

## Installation

### Windows Installation

1. **Download** the latest Windows installer:

    [![Download for Windows][1]][2]

2. **Run the installer**
    - Double-click the downloaded `.msi` file
    - You may see a Windows security warning (see below)

3. **Handle security warning** (if shown):
    - Click **"More info"**
    - Click **"Run anyway"**
    - This warning appears because the app is not yet code-signed
    - The installer is safe - code signing will be added in future releases

4. **Follow the installation wizard**
    - Accept the license agreement
    - Choose installation location (default is recommended)
    - Click **"Install"**

5. **Launch the application**
    - Find "BlueBuzzah Updater" in your Start Menu
    - Or double-click the desktop shortcut (if created)

### macOS Installation

1. **Download** the latest macOS installer:

    [![Download for macOS][3]][4]

2. **Open the DMG file**
    - Double-click the downloaded `.dmg` file
    - A new window will open with the app icon

3. **Install the application**
    - Drag the **BlueBuzzah Updater** icon to your **Applications** folder
    - Wait for the copy to complete

4. **Launch the application**
    - Open **Applications** folder
    - Double-click **BlueBuzzah Updater**
    - On first launch, you may need to:
      - Right-click → **Open** (if Gatekeeper blocks it)
      - Click **"Open"** in the security dialog

5. **Grant permissions** (if prompted):
    - The app may request disk access to detect devices
    - Go to **System Settings** → **Privacy & Security** → **Full Disk Access**
    - Enable access for BlueBuzzah Updater

## First Launch

When you launch BlueBuzzah Updater for the first time, you'll see:

1. **Welcome screen** with the 4-step wizard:
    - Step 1: Firmware Selection
    - Step 2: Device Selection
    - Step 3: Installation
    - Step 4: Complete

2. **The app will automatically**:
    - Fetch available firmware versions
    - Prepare to detect your connected devices

## Connecting Your Device

Before starting an update, make sure your BlueBuzzah device is properly connected:

### Device Requirements

**Your device must:**
- Be a CircuitPython-compatible BlueBuzzah device
- Be connected via USB cable
- Appear as a `CIRCUITPY` drive on your computer
- Contain a `boot_out.txt` file (automatically created by CircuitPython)

### How to Check Your Connection

**Windows:**
- Open **File Explorer**
- Look for a drive labeled **CIRCUITPY** or **BLUEBUZZAH**

**macOS:**
- Open **Finder**
- Look for a volume named **CIRCUITPY**or **BLUEBUZZAH** in the sidebar

### Troubleshooting Connection Issues

**Device not showing up?**
1. The device(s) must be powered on
2. Try a different USB cable (some cables only provide power/charging)
3. Try a different USB port on your computer
4. Unplug and replug the device
5. Press the RESET button on your device (if available)
6. See the full [Troubleshooting](Troubleshooting) guide for more help

## What's Next?

Now that you're set up, you're ready to update your device:

1. **[User Guide](User-Guide)** - Follow the step-by-step update process
2. **[Understanding Device Roles](User-Guide#understanding-device-roles)** - Learn about PRIMARY and SECONDARY devices
3. **[Troubleshooting](Troubleshooting)** - If something goes wrong

[1]: https://github.com/BlueBuzzah/BlueBuzzah-Updater/blob/main/assets/download-windows.png?raw=true
[2]: https://github.com/BlueBuzzah/BlueBuzzah-Updater/releases/latest/download/BlueBuzzah_Updater_x64_en-US.msi "Download for Windows"
[3]: https://github.com/BlueBuzzah/BlueBuzzah-Updater/blob/main/assets/download-macos.png?raw=true
[4]: https://github.com/BlueBuzzah/BlueBuzzah-Updater/releases/latest/download/BlueBuzzah_Update