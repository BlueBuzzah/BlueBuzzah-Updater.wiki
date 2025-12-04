# Understanding Device Roles

BlueBuzzah devices work together in pairs, with one device acting as the coordinator and the
other as a listener. This guide explains how device roles work and how to choose the right role
for each device.

## What Are Device Roles?

When you update your BlueBuzzah devices, you can assign each device one of two roles:

### PRIMARY Device
- **Acts as the coordinator**
- Broadcasts signals to the SECONDARY device
- Controls the timing and coordination of operations
- **Use this role for:** The main/master device in your setup

### SECONDARY Device
- **Acts as the listener**
- Receives signals from the PRIMARY device
- Responds to commands from the PRIMARY device
- **Use this role for:** The follower/slave device in your setup

## How Roles Work Together

```mermaid
graph LR
    A[PRIMARY<br/>Sender] -->| Broadcast | B[SECONDARY<br/>Receiver]
    style A fill:#35B6F2,stroke:#35B6F2,color:#0a0a0a
    style B fill:#05212D,stroke:#35B6F2,color:#fafafa
```

1. **PRIMARY broadcasts** - Sends commands and data
2. **SECONDARY listens** - Receives and responds
3. **Synchronized operation** - Both devices work in coordination

## Single Device Setups

**Updating only one device?**
- You can choose either PRIMARY or SECONDARY role
- For single-device setups, PRIMARY is required
- The device will work independently without needing a paired device

## Dual Device Setups

**Updating two devices at once?**
- One device **must** be PRIMARY
- One device **must** be SECONDARY
- Both devices will be updated with the same firmware version
- Role configuration is automatically written during installation

### Choosing Which Device Gets Which Role

Consider your physical setup:
- **PRIMARY**: Assign to the device that will be the main controller
- **SECONDARY**: Assign to the device that will respond to the PRIMARY

> [!TIP]
> If you're not sure, it doesn't matter which physical device gets which role. you can always reassign roles in future updates.

## How Roles Are Configured

The BlueBuzzah Updater automatically configures device roles during installation:

### Configuration File

A `settings.json` file is created on each device with the proper role-specific settings.

#### Automatic Process

You don't need to edit any files manually! The updater handles everything:

1. You select the role in Step 2 (Device Selection)
2. Firmware is installed in Step 3
3. The settings.json file is automatically created with the correct role
4. Your device is ready to use with its assigned role

#### Changing Device Roles

Need to swap roles later?

Simply run the BlueBuzzah Updater again:
1. Connect your device(s)
2. Select the firmware version
3. Choose the new role(s) you want
4. Complete the update process

The new settings.json will overwrite the old one with the updated role.

#### Common Questions

Q: Can I have two PRIMARY devices?
A: Technically yes, but they won't communicate with each other as intended. For paired operation, you need one PRIMARY and one SECONDARY.

Q: What if I accidentally choose the wrong role?
A: No problem! Just run the updater again and select the correct role. The configuration will be updated.

Q: Do both devices need to be the same firmware version?
A: Yes. The BlueBuzzah Updater ensures all devices in a session are updated with the same firmware version for compatibility.

Q: Can I use a PRIMARY device alone?
A: Yes. A PRIMARY device can operate independently without a SECONDARY device present.

Q: Can I use a SECONDARY device alone?
A: Yes, but it will be waiting to receive commands from a PRIMARY device. For standalone use, PRIMARY role is recommended.

#### Visual Guide: Selecting Roles

When you reach Step 2: Device Selection in the updater:

1. One device connected:
    - Choose PRIMARY or SECONDARY from the dropdown
    - PRIMARY recommended for single-device use
2. Two devices connected:
    - First device: Select a role (e.g., PRIMARY)
    - Second device: Select the other role (e.g., SECONDARY)
    - Both dropdowns available for easy assignment
3. Click "Next" to proceed to installation

## Related Documentation

- **[User Guide](User-Guide)** - Complete firmware update walkthrough
- **[Therapy Profiles](Therapy-Profiles)** - Configure stimulation profiles on your devices
- **[Getting Started](Getting-Started)** - Installation and first-time setup
