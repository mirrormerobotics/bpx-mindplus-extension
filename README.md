# Using BPX with Mind+

English | [中文](README.zh-CN.md)

The BPX Robot extension connects to BPX, controls it, and reads its state from Mind+ V2 Python blocks. See the [block overview](extension/README.en.md#5-confirm-that-the-bpx-blocks-are-available) and [example programs](extension/README.en.md#8-common-blocks-and-usage).

The extension bundles [BPX SDK 1.0.9](https://github.com/mirrormerobotics/bpx_sdk_open) for 64-bit Windows CPython 3.8–3.14. The SDK selects the native module for the running Python version. 32-bit Python and PyPy are unsupported.

## Blocks

The blocks are under the "BPX Robot" category:

- Connection: connect BPX at (IP), connected?, disconnect
- Posture and actions: stand up, lie down, emergency stop (software), reset joints (ground-contact pose required), left flip / right flip, jump up / front / back / left / right
- Gaits: walking, running, pace, bound, bipedal, inverted bipedal, pronk
- Motion: velocity forward, lateral, yaw; velocity for a number of seconds, then stop; stop moving
- State: battery level (%), IMU roll / pitch / yaw, motion state, current gait, current sub-gait

## Example Programs

For the full steps to connect the robot and load the extension, see: [English Guide](extension/README.en.md) | [中文教程](extension/README.zh-CN.md)

The following examples use extension version 0.1.4. Each image shows a separate program. Replace the example IP with the actual robot IP.



### 1. Joint Reset

**BPX joint reset (ground-contact pose required)** sends one zero-position request and then waits for one second. It does not make the robot stand and is not a normal stop command.

- If the robot has already been initialized correctly, a reset is not normally required.
- Use it only when the robot instructions or technical support explicitly require zeroing.
- **Before running it, make sure the feet, shanks, and the joints between the shanks and thighs are all in contact with the ground.**

See the zeroing-pose requirement in the [official SDK Motion Control Layer documentation](https://github.com/mirrormerobotics/bpx_sdk_open#motion-control-layer).

### 2. Move at a Specified Velocity and Then Stop

For example, this block:

```text
BPX move at velocity: forward [0], lateral [0], yaw [0.2], for [4] seconds, then stop
```

uses a yaw value of `0.2` for approximately four seconds and then automatically runs the stop sequence.

![Turn at the specified velocity for 4 seconds and stop](extension/assets/en-bpx-timed-velocity.png)

It is approximately equivalent to the following structure. Repeated calls introduce a small amount of additional execution time:

```text
repeat [20] times
    BPX velocity: forward [0], lateral [0], yaw [0.2]
    wait [0.2] seconds
BPX stop moving
```

### 3. Switch Gaits

Use a **BPX use ... gait** block to select a gait. The following examples show Pace and Running.

**Pace:**

![Switch to Pace and move forward](extension/assets/en-bpx-pace-example.png)

**Running:**

![Switch to Running and move forward](extension/assets/en-bpx-running-example.png)

The example values are not guaranteed to suit every surface or robot state. Begin with a low speed under safe conditions.

### 4. Side Flip

A right-side flip can be arranged as follows:

![Right-side flip example](extension/assets/en-bpx-right-flip-example.png)

Run this action only with sufficient clear space and appropriate safety precautions.

## Support List

The current BPX Mind+ Python block extension supports:

- 64-bit Windows 10/11
- Mind+ V2.0.7 or later
- Mind+ Python Block Mode

Linux and macOS are not currently supported.

## Changelog

- **0.1.4**: Bundles BPX SDK 1.0.9 for Windows and updates Chinese block labels.

## Development Guide

- For extension development and packaging, see [English Guide](extension/README.en.md#extension-development-and-packaging) | [中文教程](extension/README.zh-CN.md#扩展开发与打包)
- For more details on Mind+ V2 extension development, see the [official Mind+ extension development docs](https://mindplus.dfrobot.com.cn/mp2/Extensions/ExtDevelopmentDocs/extension-development-overview/)
