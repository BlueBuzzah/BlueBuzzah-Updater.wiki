# User Guide

This guide walks you through the complete process of updating your BlueBuzzah device firmware
using the 4-step wizard.

## Overview

The BlueBuzzah Updater uses a simple wizard interface:

```mermaid
graph LR
    A[Step 1:<br/>Firmware Selection] --> B[Step 2:<br/>Device Selection]
    B --> C[Step 3:<br/>Installation]
    C --> D[Step 4:<br/>Complete]
    style A fill:#35B6F2,stroke:#35B6F2,color:#0a0a0a
    style B fill:#35B6F2,stroke:#35B6F2,color:#0a0a0a
    style C fill:#35B6F2,stroke:#35B6F2,color:#0a0a0a
    style D fill:#35B6F2,stroke:#35B6F2,color:#0a0a0a
```

Each step is designed to be simple and intuitive. You cannot skip steps, but you can go back to previous steps (except during active installation).

## Before You Start

Make sure you have:

- BlueBuzzah Updater installed (Getting-Started#installation)
- Your BlueBuzzah device(s) connected via USB
- Device(s) mounted as CIRCUITPY drive
- Internet connection (to download firmware)

### Step 1: Firmware Selection

When you launch the updater, you'll start at the Firmware Selection screen.

What You'll See

- List of available firmware versions from the official BlueBuzzah GitHub repository
- Release information including version number, release date, and description
- Download status indicator

What To Do

1. Browse available versions
    - Scroll through the list of firmware releases
    - Most recent version appears at the top
    - Each release shows its version number and release date
2. Read release notes (optional)
    - Click on a release to see detailed release notes
    - Check for new features, bug fixes, or important notes
3. Select a firmware version
    - Click on the firmware version you want to install
    - Recommended: Choose the latest version unless you have a specific reason to use an older
version
4. Wait for download (if needed)
    - The firmware will download automatically
    - Progress indicator shows download status
    - Downloaded firmware is cached for future use
5. Click "Next" to proceed to Device Selection

> [!TIP]
> The updater automatically caches downloaded firmware. If you select the same version  again later, it won't need to re-download.

### Step 2: Device Selection

In this step, you'll see all connected BlueBuzzah devices and assign roles.

What You'll See

- List of detected devices with their mount points
- Device information including name and connection status
- Role dropdown for each device (PRIMARY or SECONDARY)

What To Do

1. Verify your device(s) are detected
    - Connected devices appear automatically
    - Each device shows its mount point (e.g., /Volumes/CIRCUITPY on macOS or D: on Windows)
2. Assign device role(s)

2. For one device:
    - Select PRIMARY or SECONDARY from the dropdown
    - PRIMARY is recommended for single-device setups

  For two devices:
    - Assign one device as PRIMARY
    - Assign the other device as SECONDARY
    - Both roles must be different

3. Click "Next" to proceed to Installation

> [!WARNING]
> Device Not Showing Up?
> - Check USB connection
> - Verify device appears as `CIRCUITPY` or `BLUEBUZZAH` drive
> - Try unplugging and replugging the device

> [!NOTE]
> Not sure which role to choose? See Understanding-Device-Roles for detailed guidance.

### Step 3: Installation

The updater will now install the firmware on your device(s). This step happens automatically.

What You'll See

For each device:
- Overall progress bar (0-100%)
- Current stage indicator:
    - 🔄 Downloading - Preparing firmware (if not cached)
    - 🗑️ Wiping - Removing old firmware files
    - 📋 Copying - Installing new firmware files
    - ⚙️ Configuring - Writing configuration files
    - ✅ Complete - Device successfully updated
- Current file being processed (during copying stage)
- Real-time log of installation steps

What Happens

The updater performs these steps automatically:

1. Download firmware (20% progress)
    - Downloads from GitHub if not already cached
    - Extracts firmware files
2. Wipe old firmware (per device)
    - Safely removes old firmware files
    - Preserves important system files
3. Copy new firmware (per device)
    - Transfers all firmware files to the device
    - Shows each file as it's copied
    - Most time-consuming step
4. Write configuration (per device)
    - Creates config.py with the assigned role
    - Adds device-specific settings
5. Complete
    - All devices updated successfully
    - Automatically proceeds to success screen

During Installation

- Do NOT unplug devices while installation is in progress
- Do NOT close the application
- Wait for all stages to complete
- The "Back" button is disabled during installation

⏱️ How long does it take?
Typical installation takes 2-5 minutes per device, depending on firmware size and USB connection
  speed.

### Step 4: Complete

Congratulations! Your device(s) have been updated successfully.

What You'll See

- Success message with blue checkmark and glow effect
- Summary of what was updated:
    - Firmware version installed
    - Number of devices updated
    - Roles assigned to each device
- Next steps and recommendations

What To Do

1. Review the summary
    - Confirm the correct firmware version was installed
    - Verify device roles are correct
2. Safely disconnect your device(s)
    - macOS: Eject the `BLUEBUZZAH` drive before unplugging
    - Windows: Use "Safely Remove Hardware" before unplugging
3. Test your device(s)
    - Reconnect power to your device
    - Verify the new firmware is working correctly
    - Test PRIMARY/SECONDARY communication (if using two devices)
4. Click "Finish" to return to the start
    - You can perform another update if needed
    - Or close the application

### Post-Installation

Your device now has:
- Latest firmware installed
- Role configured (PRIMARY or SECONDARY)
- Configuration file (settings.json) created
- Ready to use!

## Tips and Best Practices

> [!TIP]
> - Always use the latest firmware unless you have a specific reason to use an older version
> - Keep devices plugged in throughout the entire update process
> - Update both devices in a pair at the same time to ensure they're running the same firmware version
> - Eject safely - Always eject the `BLUEBUZZAH` drive before unplugging
> - Test after updating - Verify your device works correctly after each firmware update
> - Note your roles - Remember which physical device is PRIMARY and which is SECONDARY
