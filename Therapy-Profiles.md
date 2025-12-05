# Therapy Profile Configuration

BlueBuzzah Updater allows you to configure your devices with different therapy profiles to customize the stimulation patterns.

## Overview

Therapy profiles control the behavior and stimulation pattern of your BlueBuzzah devices. After installing firmware, you can configure your devices with a specific therapy profile that best suits your needs.

## Understanding vCR Therapy

BlueBuzzah uses **vibrotactile Coordinated Reset (vCR)** therapy, which delivers gentle vibrations to your fingertips in carefully designed sequences. The goal is to provide varied sensory input that may help interrupt repetitive neural patterns.

Each therapy session stimulates your fingertips in randomized sequences. The devices coordinate wirelessly to ensure both hands receive synchronized stimulation according to your selected profile.

## Therapy Parameters

Different profiles use different combinations of these parameters:

### Pattern Type

- **Mirrored**: The same fingers activate together on both hands (e.g., both index fingers, then both middle fingers). This creates bilateral symmetric stimulation.
- **Non-mirrored**: Different fingers can activate independently (e.g., left index with right pinky). This treats all 8 fingertips as separate stimulation points.

### Jitter (Timing Variation)

Jitter adds randomness to the timing between stimulations:
- **0%**: Fixed, consistent timing between each stimulation
- **23.5%**: Variable timing that prevents predictable patterns

### Amplitude

The vibration intensity level. Most profiles use full amplitude, while the Gentle profile uses reduced intensity.

## Available Profiles

| Profile | Pattern | Jitter | Description |
|---------|---------|--------|-------------|
| **Regular** | Non-mirrored | 0% | Standard vCR with consistent timing |
| **Noisy** | Mirrored | 23.5% | Research-based protocol with timing variation |
| **Hybrid** | Non-mirrored | 23.5% | Independent patterns with timing variation |
| **Gentle** | Sequential | 0% | Lower intensity for sensitive users |

## How Profiles Differ

### Mirrored vs Non-Mirrored

**Mirrored patterns** (Noisy profile) activate the same fingers on both hands simultaneously. When your left index finger vibrates, your right index finger vibrates too. This bilateral symmetric approach targets coordination between both sides of the brain.

**Non-mirrored patterns** (Regular, Hybrid profiles) treat each fingertip independently. Your left index might vibrate while your right pinky does, creating more diverse stimulation patterns across all 8 fingertips.

### Why Jitter Matters

Profiles with jitter (Noisy, Hybrid) add unpredictability to the timing. Rather than vibrations occurring at perfectly regular intervals, there's natural variation. This prevents your brain from anticipating the next stimulation, which may enhance the therapy's effectiveness.

### Research Basis

The Noisy profile's mirrored pattern with 23.5% jitter is based on published vCR research. For more details, see [the original research study](https://pmc.ncbi.nlm.nih.gov/articles/PMC8055937/).

### Choosing a Profile

- **Regular** - Start here if you're new to BlueBuzzah. Consistent timing makes it easy to know what to expect.
- **Noisy** - The research-based protocol. Good for users comfortable with varied stimulation.
- **Hybrid** - Combines independent finger patterns with timing variation.
- **Gentle** - Lower intensity for users who prefer softer stimulation or are just getting started.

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
