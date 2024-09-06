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
| 0x00                        | Long   | Magic                       | Identifies the file type (XMTN, XIMA, XMTM)                       |
| 0x08                        | Int    | File Length                 | Length of the file including the compressed part                  |
| 0x0C                        | Int    | CRC32 Offset                | Offset to the CRC32 checksum of the animation name                 |
| 0x10                        | Int    | Compressed Part Offset      | Offset to the compressed section of the file                       |
| 0x18                        | Int    | Track 1 Node Count          | Number of nodes in the first track                                 |
| 0x1C                        | Int    | Track 2 Node Count          | Number of nodes in the second track                                |
| 0x20                        | Int    | Track 3 Node Count          | Number of nodes in the third track                                 |
| 0x24                        | Int    | Track 4 Node Count          | Number of nodes in the fourth track                                |
| [CRC32 Offset]              | UInt | CRC32 of Animation Name        | CRC32 checksum of the animation name  |
| [CRC32 Offset] + 4         | String | Animation Name              | The game reads characters until a null byte (0x00) is encountered  |
| [Compressed Part Offset] - 4 | Int  | Frame Count                 | Number of frames in the animation                                  |
| [Compressed Part Offset] | Byte array  | Compressed Block         | From this offset until the end of the file is the compressed section|   

### Decompressed Block (V1)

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