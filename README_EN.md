# KK Motion Recorder

[한국어](README_KR.md) · [Home](README.md) · [Downloads](https://github.com/Chip3323/KK_MotionRecorder/releases)

KK Motion Recorder **records gizmo-driven motion in Koikatu CharaStudio and converts it into Timeline keyframes**. It captures position and rotation for IK/FK joints and character/object roots, and provides group controls for multiple joints.

## Features

- **Normal recording**: Record new motion while Timeline is paused.
- **Overdub recording**: Record selected joints and channels while existing animation plays.
- **Group controls**: Move or rotate a whole group or a single active joint with a virtual gizmo.
- **Weights and motion damping**: Adjust per-joint position/rotation influence and smooth gizmo input.
- **Keyframe optimization**: Reduce tiny movements and approximate curved paths using keyframes and interpolation curves.
- **Recording conflict resolution**: Overwrite, merge, or discard new data that overlaps existing animation.
- **Group presets**: Reuse joint configurations and control settings across scenes.
- **Korean/English UI and Mini Mode**: Switch languages and use a compact recording window.

## Requirements

| Component | Purpose |
| --- | --- |
| CharaStudio for the original Koikatu game | Supported application. The plugin does not run in gameplay or the character maker. |
| BepInEx 5 | Plugin loading and configuration |
| Harmony 2 (`0Harmony.dll`) | Runtime integration in the BepInEx environment |
| Timeline for KK | Keyframe creation, playback, and Overdub integration |

[KK HF Patch](https://github.com/ManlyMarco/KK-HF_Patch/releases) is one way to obtain the supporting environment. You do not need to reinstall the entire patch if the required components are already present. Follow each dependency's own installation instructions.

See the [HSPlugins releases](https://github.com/IllusionMods/HSPlugins/releases) for Timeline packages, and select the KK build. Do not mix packages for different games. Motion Recorder accesses internal Timeline APIs, so compatibility can vary between forks and plugin combinations. This is not a Koikatsu Sunshine (KKS) plugin.

## Installation

1. Download the plugin DLL from [Releases](https://github.com/Chip3323/KK_MotionRecorder/releases). Regular users do not need the source archive or a compiler.
2. Close CharaStudio and back up any existing installation.
3. If the downloaded DLL has a version suffix, rename it to `KK_MotionRecorder.dll`.
4. Place it in the game's `BepInEx/plugins/` directory. Do not install duplicate copies in different subfolders.
5. Start `CharaStudio.exe`. Press **F8** if the window is hidden.

```text
Koikatu/
├── CharaStudio.exe
└── BepInEx/
    ├── core/
    │   ├── BepInEx.dll
    │   └── 0Harmony.dll
    └── plugins/
        ├── Timeline.dll
        └── KK_MotionRecorder.dll
```

This layout is an example; Timeline may also be installed in a subfolder under `plugins`.

## Quick start

1. Load a character and enable the IK/FK controls you want to manipulate.
2. Pause Timeline and place its cursor at the intended recording start time.
3. In **Recorder**, select **Normal**, **Auto**, and your target sample FPS.
4. Select guides in Studio and click **Add Selected**. If the target list is empty, preparing a recording uses the current Studio selection.
5. Click **Arm Recording**. Recording time has not started yet.
6. Click and manipulate a target's Move or Rotate gizmo. The first valid input starts recording.
7. Press **F9** and wait until the take is ready.
8. Click **Convert to Timeline**, resolving any conflicts with existing animation.
9. Play and edit the result in Timeline, then **save the Studio scene**.

A take is one recording that has not yet been converted. Takes are not automatically saved as scene animation; complete conversion and save the scene.

## Recording settings

| Setting | Description |
| --- | --- |
| Normal / Overdub | Record new motion on its own or alongside Timeline playback. |
| Auto / Pos / Rot / Both | Choose recording channels. Auto resolves channels on the first valid gizmo input. |
| Sample FPS | Target sampling rate, from 1 to 120 FPS. Only actually observed poses are recorded. |
| Follow IK Guides | Align guide display and position capture with the bone position reached by the solver. |
| Preserve Curved Paths | Approximate curved, circular, and closed paths using native position keys and Graph curves. |

Auto does not change channels during a take. Select **Both** before recording if you need position and rotation together. Disabled guide channels are unavailable. Actual sampling FPS can differ from the target depending on Studio performance.

After recording, conversion settings let you adjust tiny-motion/rotation thresholds, turn detection, and path error. Lower tolerances can produce more keys. Results approximate recorded samples; they do not reconstruct motion that was never observed between samples.

### Overdub

Pause Timeline, set its starting cursor, and select **Overdub**. Register targets from one character, arm recording, and manipulate a valid gizmo. Timeline starts playing as recording begins. Stop with F9 or at the Timeline endpoint.

Existing playback for the channels being recorded is temporarily suppressed, but their keys are not immediately deleted. Changes are applied during conversion. Playback speed must be positive. Do not change the scene, track structure, endpoint, or IK/FK configuration while recording. Unsupported external tracks and simultaneous control-parent/child manipulation may be blocked.

### Conflicts with existing animation

| Choice | Behavior |
| --- | --- |
| Overwrite | Replace existing keys inside the new recording interval; keep keys outside it. |
| Merge | Add new keys while keeping existing keys. New keys win at identical timestamps. |
| Discard | Do not apply the new recording to this joint's conflicting channels. |
| Apply to All Joints | Apply the same choice to the remaining conflicting joints. |
| Cancel Conversion - Keep Take | Cancel conversion while preserving the original Timeline and recorded take. |

Timeline data is changed after all choices are collected. Overlapping time ranges can conflict even when no keys share an exact timestamp.

## Group Controller

Select guides in Studio, register them with **Group Controller → Add**, and enable the group gizmo. Group controls also work without recording. The group and recording lists are independent; use **Add Group to Recorder** when you want to record the group.

| Setting | Behavior |
| --- | --- |
| Center | Transform all targets around the group's average position. |
| Active | Move or rotate only the highlighted joint in the group list. Orbiting and per-joint weights are bypassed. |
| World / Character Local | Choose the transform axes. Character Local in Center mode requires a single-character group. |
| Orbit + Rotate / Rotate Only | In Center mode, rotate positions and orientations around the pivot, or rotate orientations only. |
| Weighted Control | In Center mode, set each joint's position and rotation influence from 0 to 100%. |
| Motion Damping | Smooth input in **both Center and Active modes**. Enable or disable it and adjust the strength. |

Click a joint name in the group list to change the active joint. Stronger damping may introduce more lag, and motion can settle after the mouse is released. Stopping a damped recording with F9 waits for final processing. Esc or **Cancel Current Drag** restores the pose from before the drag. Committed manipulation supports Studio Undo/Redo.

Active mode does not pin other bones in world space. Connected bones may still move according to the game's IK solver and parent hierarchy.

## Presets, language, and Mini Mode

- **Presets** save one character's joint configuration, coordinate space, transform mode, weights, and damping. They do not save poses or Timeline animation. Loading validates the target character's joints, replaces the current group, and leaves the group gizmo off. The recording list remains independent.
- **KR / EN** switches the UI language at the bottom left. The selection is saved; user-defined character, joint, and preset names are not translated.
- **Min / Expand** switches between compact and full windows. Mini Mode provides status, elapsed time, target count, FPS, and core recording controls. Move the full window by its title bar and resize it from the bottom-right corner.

## Shortcuts

| Key | Action |
| --- | --- |
| F8 | Show/hide the window. If a conversion conflict dialog is open, cancel conversion and keep the take. |
| F9 | Stop recording or cancel the armed wait. |
| Esc | Cancel the armed wait, conversion dialog, or current group drag. |

## Settings and scene sharing

```text
BepInEx/config/local.koikatu.motionrecorder.cfg
BepInEx/config/KK_MotionRecorder/GroupPresets.xml
```

Window, language, recording, conversion, and group settings are stored in the configuration file. Group presets use a separate XML file. Target lists and unconverted takes are not automatically restored on the next launch. Close Studio before backing up or transferring these files.

Output uses native Timeline **GO Position / GO Rotation** keys and Graph curves. Once converted and saved in a scene, the animation is designed to play without Motion Recorder. Recipients still need Timeline for KK and the scene's character, clothing, map, and other dependencies. Check the scene in the recipient's environment before distributing it. Share the preset XML separately if you also want to share group presets.

Close Studio before replacing or removing the plugin DLL. Settings and presets can be kept separately. For release-specific changes and compatibility notes, see [Releases](https://github.com/Chip3323/KK_MotionRecorder/releases).

## Limitations and troubleshooting

- This tool records position and rotation. It is not a general recorder for scale, expressions, voice, or every Timeline model.
- Conflicting IK/FK controls on the same limb, deleted targets, scene changes, and configuration changes during recording can interrupt a take or prevent conversion.
- Overdub operates on supported channels from one character. Not every third-party track or solver combination is supported.
- Unsupported custom tracks are not automatically migrated to native tracks. Back up important scenes and the existing DLL before working.

| Symptom | Check |
| --- | --- |
| No plugin window | CharaStudio, F8, duplicate DLLs, and successful BepInEx/Timeline loading. |
| Recording stays armed | Active Move/Rotate gizmos for registered targets, recording channels, and IK/FK settings. |
| Damping has no effect | Use the group gizmo, enable damping, and check its strength. Group damping does not apply to Studio's native gizmos. |
| No generated keys | Actual motion, selected recording channels, and tiny-motion/rotation thresholds. |
| Conversion fails | Pause Timeline, finish dragging, and check take data, tolerances, and duplicate channel tracks. |
| Curved path differs | Preserve Curved Paths, Path Error, and Ignore Tiny Motion. |
| Preset cannot load | Select one target character and check joint structure and enabled channels. |

When reporting a problem, include the game, plugin/Timeline/BepInEx versions, reproduction steps, and the error message. Generated `output_log.txt` or `BepInEx/LogOutput.log` files can help identify the cause.

## Acknowledgments

Developed with reference to [ShalltyUtils](https://github.com/ShalltyB/ShalltyUtils), with assistance from ChatGPT.
