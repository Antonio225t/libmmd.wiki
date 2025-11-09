# VMD
The **VMD** (**V**ocaloid **M**otion **D**ata) are little endian ordered file that contains keyframe informations of a model or the camera.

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
| 0x04 | [Bone Keyframe](#bone-keyframe)[] | Keyframe data |


### Morphs Keyframes
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | u32 | The number of keyframes |
| 0x04 | [Morph Keyframe](#morph-keyframe)[] | Keyframe data |


### Cameras Keyframes
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | u32 | The number of keyframes |
| 0x04 | [Camera Keyframe](#camera-keyframe)[] | Keyframe data |


### Lights Keyframes
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | u32 | The number of keyframes |
| 0x04 | [Light Keyframe](#light-keyframe)[] | Keyframe data |


### Shadows Keyframes
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | u32 | The number of keyframes |
| 0x04 | [Shadow Keyframe](#shadow-keyframe)[] | Keyframe data |


### Disp/IKs Keyframes
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | u32 | The number of keyframes |
| 0x04 | [Disp/IK Keyframe](#dispik-keyframe)[] | Keyframe data |




### Bone Keyframe
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | byte[15] | The japanese name of the bone in ShiftJIS |
| 0x0F | float | The frame number |
| 0x13 | [Coordinates](#coordinates) | The Position |
| 0x1F | [Coordinates](#coordinates)  | The Rotation (in radiants) |
| 0x2B | float | The W Rotation (weight?) (in radiants) |
| 0x2F | [Bone Interpolation Curve](#bone-interpolation-curve) | The interpolation curve of the rotations |

### Bone Interpolation Curve
| Offset | Type | Description |
| :--- | :--: | :-- |
| TODO |



### Morph Keyframe
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | byte[15] | The japanese name of the bone in ShiftJIS |
| 0x0F | u32 | The frame number |
| 0x13 | float | The morph value (0.0 = completely disabled, 1.0 = completely enabled) |

### Camera Keyframe
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | u32 | The frame number |
| 0x04 | float | The camera's distance from it's origin |
| 0x08 | [Coordinates](#coordinates) | The camera Position |
| 0x14 | [Coordinates](#coordinates) | The camera Rotation (in radiants) |
| 0x20 | [Camera Interpolation Curve](#camera-interpolation-curve) | The interpolation curve section of the X Position |
| 0x24 | [Camera Interpolation Curve](#camera-interpolation-curve) | The interpolation curve section of the Y Position |
| 0x28 | [Camera Interpolation Curve](#camera-interpolation-curve) | The interpolation curve section of the Z Position |
| 0x2C | [Camera Interpolation Curve](#camera-interpolation-curve) | The interpolation curve section of the Rotation |
| 0x30 | [Camera Interpolation Curve](#camera-interpolation-curve) | The interpolation curve section of the Distance |
| 0x34 | [Camera Interpolation Curve](#camera-interpolation-curve) | The interpolation curve section of the View Angle |
| 0x38 | u32 | The View Angle (The FOV) |
| 0x3C | u8 | If the prespective is ON/OFF (`00` = ON, `01` = OFF) |

### Camera Interpolation Curve
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | s8 | The X position of the start point |
| 0x01 | s8 | The X position of the end point |
| 0x02 | s8 | The Y position of the start point |
| 0x03 | s8 | The Y position of the end point |



### Light Keyframe
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | u32 | The frame number |
| 0x04 | [Light Color](#light-color) | Color of the light |
| 0x10 | [Coordinates](#coordinates) | Direction |


### Light Color
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | float | R |
| 0x04 | float | G |
| 0x08 | float | B |



### Shadow Keyframe
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | u32 | The frame number |
| 0x04 | u8 | The mode (`00` = OFF, `01` = MODE1, `02` = MODE2) |
| 0x05 | float | The shadow range (0.1 = 0, 0.0001 = 9999)



### Disp/IK Keyframe
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | u32 | The Frame |
| 0x04 | u8 | If the Disposition is enabled (`00` for disabled `01` for enabled) |
| 0x05 | u32 | The number of the IK bones to process |
| 0x09 | [IK Keyframe](#ik-keyframe)[] | Keyframe data |

### IK Keyframe
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | byte[20] | The japanese name of the bone in ShiftJIS |
| 0x14 | u8 | If the IK is ON/OFF (`00` = OFF, `01` = ON) |



### Coordinates
| Offset | Type | Description |
| :--- | :--: | :-- |
| 0x00 | float | X |
| 0x04 | float | Y |
| 0x08 | float | Z |

