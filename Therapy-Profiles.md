# Therapy Profile Configuration

BlueBuzzah Updater allows you to configure your devices with different therapy profiles to customize the stimulation patterns.

## Overview

Therapy profiles control the behavior and stimulation pattern of your BlueBuzzah devices. After installing firmware, you can configure your devices with a specific therapy profile that best suits your needs.

## Available Profiles

| Profile | Description |
|---------|-------------|
| **Regular** | Default vCR pattern - non-mirrored, no jitter |
| **Noisy** | Mirrored pattern with 23.5% jitter for varied stimulation |
| **Hybrid** | Non-mirrored pattern with 23.5% jitter |
| **Gentle** | Lower amplitude with sequential pattern for sensitive users |

### Choosing a Profile

- **Regular** - Start here if you're new to BlueBuzzah. This is the standard vCR pattern.
- **Noisy** - Adds variation to the stimulation with jitter and mirrored patterns.
- **Hybrid** - Combines standard non-mirrored patterns with jitter variation.
- **Gentle** - Recommended for users who prefer lower intensity or are sensitive to stimulation.

## Configuration Workflow

The therapy configuration wizard guides you through a 4-step process:

### Step 1: Profile Selection

Select the therapy profile you want to apply to your devices. Each profile displays a description to help you choose.

### Step 2: Device Selection

The updater auto-detects connected BlueBuzzah devices. Select the device(s) you want to configure:
- Choose **one device** for single-device setup
- Choose **two devices** for paired PRIMARY/SECONDARY setup

### Step 3: Configuration

The app applies your selected profile to each device:
- 🔌 **Connecting** - Establishes communication with the device
- 📤 **Sending** - Transfers the profile configuration
- 🔄 **Rebooting** - Restarts the device to apply changes
- ✅ **Complete** - Profile successfully applied

> [!WARNING]
> Do not unplug your devices or close the application during configuration.

### Step 4: Complete

A success screen confirms your devices are configured with the selected profile. You can safely disconnect your devices.

## Changing Profiles

You can reconfigure your devices with a different profile at any time:

1. Launch BlueBuzzah Updater
2. Select **Configure Therapy** from the home screen
3. Choose a new profile and follow the configuration wizard

Previous profile settings are replaced when you apply a new profile.

## Related Documentation

- **[Getting Started](Getting-Started)** - Initial setup and installation
- **[User Guide](User-Guide)** - Complete firmware update walkthrough
- **[Understanding Device Roles](Understanding-Device-Roles)** - PRIMARY vs SECONDARY device configuration
