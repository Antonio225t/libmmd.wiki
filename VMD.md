# VMD
The **VMD** (**V**ocaloid **M**otion **D**ata) file contains keyframe informations.

## Description
This file can be used for storing keyframe informations about:
* When applied to the camera: The camera, light and shadow;
* When applied to a model: The bones, morphs and IK bones.
There are two versions and I'll cover the second version because the first is not very known to me (Antonio225 speaking here).

## Data structure
This is how the data is structured in the `VMD` file:

| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | byte[30] | Magic. `Vocaloid Motion Data file` for version 1 or `Vocaloid Motion Data 0002` for version 2 |
| 0x1E | byte[20] | The name of the model used to save the keyframes encoded in ShiftJIS. NOTE: In version 1 it's `byte[15]` not `byte[20]` |
| n | [Bones Keyframes](#bones-keyframes) | The keyframes of the model's bones |
| n | [Morphs Keyframes](#morphs-keyframes) | The keyframes of the model's morphs |
| n | [Cameras Keyframes](#cameras-keyframes) | The keyframes of the camera position |
| n | [Lights Keyframes](#lights-keyframes) | The keyframes of the camera lightness |
| n | [Shadows Keyframes](#shadows-keyframes) | The keyframes of the camera self-shadow |
| n | [Disp/IKs Keyframes](#dispiks-keyframes) | The keyframes of the model's disposition & IK bones |

### Bones Keyframes
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | u32 | The number of keyframes |
| 0x04 | [Bone Keyframe[]](#bone-keyframe) | Keyframe data |

### Morphs Keyframes
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | u32 | The number of keyframes |
| 0x04 | [Morph Keyframe[]](#morph-keyframe) | Keyframe data |

### Cameras Keyframes
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | u32 | The number of keyframes |
| 0x04 | [Camera Keyframe[]](#camera-keyframe) | Keyframe data |

### Lights Keyframes
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | u32 | The number of keyframes |
| 0x04 | [Light Keyframe[]](#light-keyframe) | Keyframe data |

### Shadows Keyframes
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | u32 | The number of keyframes |
| 0x04 | [Shadow Keyframe[]](#shadow-keyframe) | Keyframe data |

### Disp/IKs Keyframes
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | u32 | The number of keyframes |
| 0x04 | [Disp/IK Keyframe[]](#dispik-keyframe) | Keyframe data |



### Bone Keyframe
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | byte[15] | The japanese name of the bone in ShiftJIS. |
| 0x0F | float | The frame position of the keyframe |
| 0x13 | [Coordinates](#coordinates) | The Position |
| 0x1F | [Coordinates](#coordinates)  | The Rotation |
| 0x2B | float | The W Rotation (weight?) |
| 0x2F | [Bone Interpolation Curve](#bone-interpolation-curve) | The interpolation curve of the rotations |

### Bone Interpolation Curve
| Offset | Type | Description |
| :--- | :--: | :-- |
| TODO |


### Morph Keyframe


### Camera Keyframe
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | u32 | The frame number |
| 0x04 | float | The camera's distance it's origin |
| 0x08 | [Coordinates](#coordinates) | The camera position |
| 0x14 | [Coordinates](#coordinates) | The camera rotation |
| 0x20 | [Camera Interpolation Curve Section](#camera-interpolation-curve-section) | The interpolation curve section of the X Position |
| 0x24 | [Camera Interpolation Curve Section](#camera-interpolation-curve-section) | The interpolation curve section of the Y Position |
| 0x28 | [Camera Interpolation Curve Section](#camera-interpolation-curve-section) | The interpolation curve section of the Z Position |
| 0x2C | [Camera Interpolation Curve Section](#camera-interpolation-curve-section) | The interpolation curve section of the Rotation |
| 0x30 | [Camera Interpolation Curve Section](#camera-interpolation-curve-section) | The interpolation curve section of the Distance |
| 0x34 | [Camera Interpolation Curve Section](#camera-interpolation-curve-section) | The interpolation curve section of the View Angle |
| 0x38 | u32 | The View Angle |
| 0x3C | u8 | If the prespective is disabled (`00` for prespective enabled, `01` for prespective disabled) |


### Camera Interpolation Curve Section
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | s8 | The X position of the start point |
| 0x01 | s8 | The X position of the end point |
| 0x02 | s8 | The Y position of the start point |
| 0x03 | s8 | The Y position of the end point |




### Coordinates
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | float | X |
| 0x04 | float | Y |
| 0x08 | float | Z |

