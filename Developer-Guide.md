# Overview

The generated code documentation is available both in the `/docs` folder and here: [https://thegoldenproof.github.io/OMIDIV/hierarchy.html](https://thegoldenproof.github.io/OMIDIV/hierarchy.html).

In this development guide, I will try to go into detail about how specific things in OMIDIV work, particularly things that are too big for the code documentation to cover, or things that required specific design choices to be made.

This guide assumes you have knowledge of Unity and Dear ImGui.

## Setup
Setup instructions are to-do. I haven't tried cloning the repository yet, but it should be as simple as installing Unity editor and cloning the repo and adding it to Unity Hub. I occasionally update the editor version. Currently, the Unity version is 2023.2.20f1. In the event that the setup is not straightforward and you have errors, make an issue and I will start looking into it.

## OMIDIV Structural Overview

In general, OMIDIV works like this:  
* Each visualization is a Unity scene, and will be the only loaded scene at a time.  
* Most scripts inherit from the `OmidivComponent` object, which provides overrideable methods that are subscribed to certain events, much like Unity messages. See the [`OmidivComponent` documentation](https://thegoldenproof.github.io/OMIDIV/class_omidiv_component.html) for more info.  
* The component that inherits from `VisualsComponent` will probably be on an object called `MIDI` and will probably make its visuals as child objects of that object. There can theoretically be multiple of these in a scene.  
* There are also a number of other objects in the scene, most of which will be prefabs, containing something that affects the world (like a light, an audio source, a camera, etc.) and a controller script that inherits from `OmidivComponent`.  
* Those components do things when certain events happen, such as restarting the audio when the restart event is triggered.
* The `Required` prefab contains things required for the scene to function properly, and should be included in every visualization scene, and only once.

## OMIDIV Startup

The first scene you should see when opening the project is `#Loading` scene. It is the startup scene, and contains two objects. One, `SceneRegisterer`, has a single script which purpose is to look at all the scenes in the build settings, figure out which ones are midi visualizations, and add them to a list that is what shows when you click on the View menu in the client. The other, ImGui, is responsible for the entire UI. The ImGui object is set to persist across scenes. (Note that this object also has an inactive camera child object because the Dear ImGui script requires but curiously does not use it). When the loading scene has finished gathering all the scenes, it switches to the first scene, which will by default be the first valid scene in the build list (probably Standard3D). You can override this with a field on the `SceneRegisterer` object.  

## `ConfigTag`s and Config

Once the visualization scene is loaded, there will be a few objects in the scene, most of them prefabs. Some of them will have a specific value overridden on them: The `ConfigTag`. If this isn't unique, for example, if you changed the `s3d` tag on the Standard3D camera to `c3d` (whats used for Circle3D), then the camera's default position would be the same between scenes, which is probably not what you want to happen for something like a camera. On the other hand, some components do share config tags across scenes. Most (in fact, currently all) of these are because they don't save any config to a config file, but may be used if you have a component with global settings that you think should apply to all scenes it's in.  

The way Config works in OMIDIV isn't exactly a "global persistent settings". Well, you could use it as a form of global settings, but they aren't persistent, meaning they won't be saved and loaded when you close and open OMIDIV. They are only saved and loaded from the File menu, and the reason for this is that the Config was meant to be "per-midi", meaning something you would save alongside each midi you visualize so that you can easily recreate the visualization without having to remember all of your settings yourself.  
For persistent settings, use Unity's `PlayerPrefs` persistent small data class. See [`FFmpegWrapper2`'s config functions](https://github.com/TheGoldenProof/OMIDIV/blob/04668c57abd39a234b76f46a129f0be4ad2f0d13/Assets/Scripts/VideoExport/FFmpegWrapper2.cs#L237) for an example. That is used so that the recording settings are retained after closing OMIDIV.  

### How does the Config class actually work?

The config class is effectively a wrapper around a map that maps a string to an array of bytes with functions to write and read this map to and from a binary file. (Side note: config files are not transferable across systems with different endianness. Not that it matters, because OMIDIV only supports little endian systems because midi files are written in big-endian and reversed by the midi parser. Not that that matters either, because most processors are little-endian anyway, unless you're trying to run this on a spaceship.) The format for these binary files is relatively simple: first there's a byte with the length of any header information in bytes, which is currently only 1. The only byte in the header comes next, the config version, which is currently 2. That way OMIDIV can still read older versioned config files if this format should change. If this format should change, those two bytes are (probably) guaranteed to be first. Next is the map. For each thing in the map, the key is written with its length prepended ([see here](https://learn.microsoft.com/en-us/dotnet/api/system.io.binarywriter.write?view=net-8.0#system-io-binarywriter-write(system-string))) (also, the difference between config version 1 is that it used null-terminated strings. OMIDIV-CPP used this). After the config key is the value, also with its length prepended with an unsigned 4-byte integer just like the strings. And that's it.

## Video Export

A lot of the funkiness that goes on in OMIDIV is to support the way that video exporting works. Here I will go over how frames are sent from Unity to FFmpeg, and how the simulation changes to match the maximum framerate to create lagless videos.

### The Unity Renderer Side

Here's the idea: Unity has a thing called Render Features and Render Passes. These are processors that can work with the graphics from a camera. They unfortunately don't have direct access to the pixels of a frame, which is kept on the GPU, and reading an entire frame of pixels from the GPU on demand is slow. Instead, render passes just send commands to the GPU to do things. That said, Unity does give you the ability to tell the GPU "hey, whenever its convenient for you, will you send me this frame?" through the `AsyncGPUReadback` class, which you can see used [here](https://github.com/TheGoldenProof/OMIDIV/blob/1dbd58db0c1eda62da90ee916f7bbca70927db82/Assets/Scripts/VideoExport/FFmpegRenderFeature.cs#L22).  
Now, there's a few quirks with this function:  
First, if you want to process things first, such as resizing the frame, changing from linear colorspace to sRGB, and changing the format the pixels are stored in, all of which need to be done, you have to tell the gpu to copy the frame to a different block of data (a texture) and then retrieve that from the GPU.  
The other, considerably more annoying quirk of `AsyncGPUReadback` is that it doesn't retrieve the frames in order. It will be roughly in order, but not one or two frames may be shuffled around. (My theory for what causes this is that if the readback happens frequently, it will wait and send 2-4 back at once, which may cause the callback function to be called out of order). Because of this, we have to keep track of the frame number for each request, and then store and reorder them. This is done in `FFmpegWrapper2`.

### The FFmpeg Side

When playback starts with recording enabled, the `VideoRecorder` will start the ffmpeg and tells it roughly this through the command line: "I will be giving you raw frames through this the Standard Input. These frames will be (some dimensions) and an array of ARGB32 pixels. Output a video with X frames per second using ... video format." (Going from 0 FFmpeg experience to crafting this command was by far the hardest part of implementing video rendering, and took me months). Then, the when the render feature sees that we're recording, it will start sending completed frames to the `FFmpegWrapper2` along with their frame number. These frames get stored in a buffer based on the frame number, and when the buffer is full (specifically, when we receive a frame outside of the buffer), we write all the in-order frames to FFmpeg's Standard Input, then clear those frames from the buffer, then move all the frames still waiting on earlier frames forward, then finally write the new frame into the buffer. The wrapper also has the infrastructure to support reencoding the video afterwards, such as to reduce the file size, but this is currently not used (you can do that yourself). 

### The Unity Gameplay Loop

The purpose of including the video export feature was that not everyone has computers powerful enough to either render at smooth framerates or do so while running a screen recording software like OBS. Additionally, its possible that future or user visualizations could be graphically or processingly intensive, or that you want to render a midi with 3 million notes smoothly. The point is: the recording needed to be framerate dependent. There were a few challenges with this. To describe those, first I need to describe how the OMIDIV update loop worked before.

### The Omidiv Loop

When playing back a midi with something like Standard3D visualization, how fast should the visuals move? Not just how fast, but how do you translate a midi note length into a pixel length? The midi file format itself measures notes (and every other duration) in "ticks". So, a X note will always be Y ticks regardless of the tempo. Now, all we have left to do is move the notes by a set amount every tick, then the play speed will be determined by the tick rate. In OMIDIV, this set amount is 1, seen as the second argument [here](https://github.com/TheGoldenProof/OMIDIV/blob/1dbd58db0c1eda62da90ee916f7bbca70927db82/Assets/Scripts/MidiManager.cs#L206). That will then be scaled by the global scale and the length factor. Now that the amount the note moves is completely dependent on the tick rate, all we have to do is figure out how to call this every tick, and change the tick rate when the tempo changes. And lucky us! Unity has just the thing: the FixedUpdate loop - a frame-independent, update function called at a fixed tick rate that can be manually changed. Thus, if we set the FixedUpdate rate to the tick rate, we can just move the notes by 1 in the FixedUpdate function and note movement has been completely implemented in a way that will automatically respond to tempo changes.

### The Update Loop When Recording

Adding the video export feature introduced a unique challenge to this system. Normally, games and simulations are built to be independent of framerate by scaling movement based on the amount of time between updates, via the physics formula `distance (per frame) = speed * time (per frame)`. Normally, the time per frame is variable, but when recording, the time per frame needs to be fixed to exactly 1/video framerate. For that reason, delta time in OMIDIV needs to come from a time source that is Unity's `Time.deltaTime` when not recording, and `1/video framerate` when recording. This is the [`FrameDeltaTime`](https://thegoldenproof.github.io/OMIDIV/class_omidiv_component.html#a2af8bb1479c2745f86a1c47fc4608168). If only it were just that easy though. As I described earlier, OMIDIV doesn't move its objects every frame, they move every midi tick.