## Introduction

`AnimationManager` is a library designed for managing the reading and writing of Level5 animation files. It supports various file formats used in Level5 games, including:

- **XMTN**: Bone Animation
- **XIMA**: UV Animation
- **XMTM**: Image Animation

## Version Compatibility

The library supports three versions of animation files, corresponding to different periods of game releases:

- **V1**: For all games released before 2011
- **V2**: For games released between 2012 and 2016
- **V3**: For games released after 2016

Each version includes specific handling and formatting requirements to accommodate changes and improvements in the animation file formats over time.

## Hexadecimal Format Analysis

The hexadecimal data of these files is divided into two main parts:

1. **Header Section**: 
   - This section contains crucial information about the file, including:
     - **Magic Code**: Identifies the file type (e.g., XMTN, XIMA, XMTM).
     - **Offsets**: Specifies various offsets within the file.
     - **Animation Name**: The name of the animation, read until a null terminator is encountered.
     - **Frame Count**: The number of frames in the animation.

2. **Compressed Section**:
   - This part of the file is compressed to reduce its size.
   - To decompress this block, you can use tools like Karamaru, or utilize the decompression functions provided directly by the library.
   - The structure of the decompressed block varies depending on the version

### Header

| Offset                        | Type   | Name                        | Description                                                        |
|-------------------------------|--------|-----------------------------|--------------------------------------------------------------------|
| `0x00`                        | long | Magic                       | Identifies the file type (XMTN, XIMA, XMTM)                       |
| `0x08`                        | int    | File Length                 | Length of the file including the compressed part                  |
| `0x0C`                        | int    | CRC32 Offset                | Offset to the CRC32 checksum of the animation name                 |
| `0x10`                        | int    | Compressed Part Offset      | Offset to the compressed section of the file                       |
| `0x18`                        | int    | Track 1 Node Count          | Number of nodes in the first track                                 |
| `0x1C`                        | int    | Track 2 Node Count          | Number of nodes in the second track                                |
| `0x20`                        | int    | Track 3 Node Count          | Number of nodes in the third track                                 |
| `0x24`                        | int    | Track 4 Node Count          | Number of nodes in the fourth track                                |
| [CRC32 Offset]              | uint | CRC32 of Animation Name        | CRC32 checksum of the animation name  |
| [CRC32 Offset] + 4         | string | Animation Name              | The game reads characters until a null byte (0x00) is encountered  |
| [Compressed Part Offset] - 4 | int  | Frame Count                 | Number of frames in the animation                                  |
| [Compressed Part Offset] | byte array  | Compressed Block         | From this offset until the end of the file is the compressed section|   

### Decompressed Block (V1)

The beginning of the file contains the **table**, where elements are organized based on the number of nodes in each track. For example, if Track 1 has 10 elements and Track 2 has 3 elements, the first 10 elements will belong to Track 1, and the next 3 elements will belong to Track 2.

#### Table Declaration

| Offset | Type   | Name                | Description                    |
|--------|--------|---------------------|--------------------------------|
| `0x00` | `int`  | Node Offset          | Offset to the node data block  |
| `0x04` | `int`  | Keyframe Offset      | Offset to keyframe data        |
| `0x08` | `int`  | Diff Keyframe Offset | Offset to different keyframes  |
| `0x0C` | `int`  | Data Offset          | Offset to the data block       |
| `0x10` | `int`  | Empty Value          | Unused or empty value          |

Once you have this structure, you move to the **Node Offset** to read the node block.

#### Node Block Structure

| Offset  | Type   | Name          | Description                                                    |
|---------|--------|---------------|----------------------------------------------------------------|
| `0x00`  | `uint`  | Node CRC32    | CRC32 checksum for the node                                    |
| `0x04`  | `byte` | Type          | Defines the type of the node (see the table below)             |
| `0x05`  | `byte` | Data Type     | 1 = HalfFloat, 2 = Float, 3 = Short                            |
| `0x06`  | `byte` | IsMainTrack   | 0 = False, 1 = True                                            |
| `0x07`  | `byte` | Unknown       | Unknown value                                                  |
| `0x08`  | `int`  | Frame Start   | Starting frame of the animation sequence                       |
| `0x0C`  | `int`  | Frame End     | Ending frame of the animation sequence                         |
| `0x10`  | `int`  | DataCount     | Number of data entries                                         |
| `0x14`  | `int`  | DiffFrameCount| Number of different frames                                     |
| `0x18`  | `int`  | DataByteSize  | Byte size of data                                              |
| `0x1C`  | `int`  | DataVectorSize| Size of the data vector                                        |
| `0x20`  | `int`  | DataVectorLength | Length of the data vector                                  |
| `0x24`  | `int`  | DiffFrameLength | Length of the different frames                            |
| `0x28`  | `int`  | FrameLength   | Total frame length                                             |
| `0x2C`  | `int`  | DataLength    | Total data length                                              |

#### Node Types

| Value | Type Name            |
|-------|----------------------|
| `0x00`| None                 |
| `0x01`| Bone Location        |
| `0x02`| Bone Rotation        |
| `0x03`| Bone Scale           |
| `0x04`| UV Move              |
| `0x05`| UV Scale             |
| `0x07`| Texture Brightness   |
| `0x08`| Texture Unknown      |
| `0x09`| Unknown              |

### Reading Animation Data

Once the table and node structures are understood, the next step is to extract and decode the animation data. It's important to note that in **Version 1 (V1)** of the format, the system for storing animations is quite particular. The file first writes the **data index**, which points to the data, without skipping any frames. Then, it writes the actual **frame data**. This can make reading the data seem strange and unnecessarily increases the file size.

#### Example:
Consider an animation where a transformation occurs from frame 0 to frame 10. In this example, we ignore the specific data types (which are typically `short`). The **index section** would contain:

`0 0 0 0 0 0 0 0 0 0` — 10 values, each representing a frame index, more precisely frames `0 1 2 3 4 5 6 7 8 9`

The **frame section** would contain:

`0 A` — where `0` indicates that the animation starts at frame 0, and `A` (hexadecimal for 10) indicates that it ends at frame 10.

This structure results in the same data being repeated multiple times for each frame in the index, even if the transformation only happens over a specific range of frames. Although it makes locating frame data straightforward, it increases the file size unnecessarily.

#### Procedure for Reading Animation Data

1. **Read the Frame Data Indexes:**
   - The process starts by navigating to the **KeyFrameOffset**.
   - The file contains multiple `short` values, each representing the data index for each frame. These values are read, converted into integers, and filtered to remove any duplicate values. Since the system does not skip any frames, there may be many repeated indexes.

2. **Read the Different Frame Indexes:**
   - After reading the data indexes, the next step is to retrieve the **different frame indexes** from the **DifferentKeyFrameOffset**.
   - These indexes represent the actual frame numbers where a transformation occurs. These values are read as `short` integers and stored in an array for further processing.

3. **Iterate Over Each Frame:**
   - For each frame in the **differentFrames** array, the corresponding data index is located. This data index tells us where the data for the frame starts.
   - The system seeks to the **DataOffset** for each frame. The offset is calculated based on the frame’s index and the size of the data vector, which is determined by the **DataVectorSize**.

4. **Initialize the Animation Data Array:**
   - An array is initialized to store the decoded data for each frame. The size of this array is based on the **DataVectorSize**, which defines the number of components (e.g., translation, rotation) each frame contains.

5. **Decode the Animation Data:**
   - The decoding process depends on the **DataType** for each frame:
     - **HalfFloat (Type 1):** If the data type is `1`, the values are read as `short` integers and normalized by dividing by `0x7FFF`.
     - **Float (Type 2):** If the data type is `2`, the values are read directly as `float` numbers.
     - **Short (Type 3):** If the data type is `3`, the values are read as `short` integers.
   - If the system encounters an unknown data type, it throws an error, indicating that the type is not implemented.

6. **Repeat for All Frames:**
   - The entire process is repeated for all frames in the **differentFrames** array, decoding the data for each frame until the entire animation sequence has been processed.

## Usage

To use `AnimationManager`, include it in your C# project and follow the methods provided to read from and write to the supported animation file formats. Ensure that you select the appropriate version based on the release date of the game to ensure compatibility and proper functionality.

## Examples

### Reading an Animation File

```csharp
using StudioElevenLib.Level5.Animation;

// Initialize the animation manager with a stream containing the file data
AnimationManager myAnimation = new AnimationManager(animationStream);

// Print some information about the animation
Console.WriteLine(myAnimation.Version);
Console.WriteLine(myAnimation.AnimationName);
```

### Create an Animation File

```csharp
using StudioElevenLib.Level5.Animation;

// Initialize the animation manager
AnimationManager myAnimation = new AnimationManager();

// Add Animation detail
myAnimation.Format = "XMTN";
myAnimation.Version = 1;
myAnimation.AnimationName = "MyAnimation";
myAnimation.FrameCount = 1;

// Add a track
// To do

// Save animation data
File.WriteAllBytes("myAnimation.mtn2", animationManager.Save());
```

---