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