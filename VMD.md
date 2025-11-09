# VMD
The **VMD** (**V**ocaloid **M**otion **D**ata) file contains keyframe informations.

## Description
This file can be used for storing keyframe informations about:
* When applied to the camera: The camera, light and shadow;
* When applied to a model: The bones, morphs and IK bones.
There are two versions and I'll cover the second version because the first is not very known to me (Antonio225 speaking here).

## Data structure
This is how the data is structured in the `VMD` file:
1. [File header](#file-header)
2. [Bones Keyframes](#bones-keyframes)
3. [Morph Keyframes](#morph-keyframes)
4. [Camera Keyframes](#camera-keyframes)
5. [Light Keyframes](#light-keyframes)
6. [Shadow Keyframes](#shadow-keyframes)
7. [Disp/IK Keyframes](#disp-ik-keyframes)

### File header
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | byte[30] | Magic. `Vocaloid Motion Data file` for version 1 or `Vocaloid Motion Data 0002` for version 2. |
| 0x1E | byte[20] | The name of the model used to save the keyframes encoded in ShiftJIS. NOTE: In version 1 it's `byte[15]` not `byte[20]` |

### File body
#### Bones Keyframes
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | u32 | The number of keyframes |
| 0x04 | [Bone Keyframe[]](#bone-keyframe) | The list of keyframes |

##### Bone Keyframe
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | byte[15] | The japanese name of the bone in ShiftJIS. |
| 0x0F | float | The frame position of the keyframe |
| 0x13 | float | The X position |
| 0x17 | float | The Y position |
| 0x1B | float | The Z position |
| 0x1F | float | The X rotation |
| 0x23 | float | The Y rotation |
| 0x27 | float | The Z rotation |
| 0x2B | float | The W rotation (weight?) |
| 0x2F | [Bone Interpolation Curve](#bone-interpolation-curve) | The interpolation curve of the rotations |

##### Bone Interpolation Curve

| Offset | Type | Description |
| :--- | :--: | :-- |
TODO
