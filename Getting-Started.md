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
     ![Drag app to Applications folder][5]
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

1. **Home screen** with two options:

   - **Update Firmware** - Install new firmware on your devices
   - **Configure Therapy** - Set up therapy profiles on your devices

2. **The app will automatically**:
   - Check for app updates (and prompt you to install if available)
   - Fetch available firmware versions from GitHub
   - Prepare to detect your connected devices

## Connecting Your Device(s)

Before starting an update, make sure your BlueBuzzah device is properly connected:

### Device Requirements

**Your device must:**

- Be a BlueBuzzah device (Adafruit Feather nRF52840)
- Be connected via USB cable
- Be detected as a serial port by your computer

The app uses DFU (Device Firmware Update) protocol to communicate with your device over the serial connection.

### How to Check Your Connection

**Windows:**

- Open **Device Manager**
- Look for a new entry under **Ports (COM & LPT)** when you connect your device

**macOS:**

- The device will appear as a serial port (e.g., `/dev/cu.usbmodem*`)
- The app auto-detects connected BlueBuzzah devices

### Troubleshooting Connection Issues

**Device not detected?**

1. Ensure the device is powered on
2. Try a different USB cable (some cables only provide power/charging, not data)
3. Try a different USB port on your computer
4. Unplug and replug the device
5. Double-tap the RESET button to enter bootloader mode

## Automatic App Updates

BlueBuzzah Updater checks for updates automatically when you launch the app. If a new version is available:

1. A dialog will appear showing the new version and release notes
2. Click **"Download & Install"** to update
3. The app will download the update, install it, and restart automatically

You can dismiss the update dialog if you prefer to update later - the app will check again on next launch.

## What's Next?

Now that you're set up, you're ready to use BlueBuzzah Updater:

1. **[User Guide](User-Guide)** - Follow the step-by-step firmware update process
2. **[Therapy Profiles](Therapy-Profiles)** - Configure device stimulation profiles
3. **[Understanding Device Roles](Understanding-Device-Roles)** - Learn about PRIMARY and SECONDARY devices

[1]: https://github.com/BlueBuzzah/BlueBuzzah-Updater/blob/main/assets/download-windows.png?raw=true
[2]: https://github.com/BlueBuzzah/BlueBuzzah-Updater/releases/latest/download/BlueBuzzah_Updater_x64_en-US.msi "Download for Windows"
[3]: https://github.com/BlueBuzzah/BlueBuzzah-Updater/blob/main/assets/download-macos.png?raw=true
[4]: https://github.com/BlueBuzzah/BlueBuzzah-Updater/releases/latest/download/BlueBuzzah_Update
[5]: assets/macos-dmg.png "Drag to Applications"
