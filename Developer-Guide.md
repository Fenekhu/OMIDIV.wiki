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
* The component responsible for creating the visuals inherits from `MidiScene`, and there should only be one per scene. See [`MidiScene` documentation](https://thegoldenproof.github.io/OMIDIV/class_midi_scene.html) for more info.  
* The component that inherits from `MidiScene` will probably be on an object called `MIDI` and will probably make its visuals as child objects of that object.  
* There are also a number of other objects in the scene, most of which will be prefabs, containing something that affects the world (like a light, an audio source, a camera, etc.) and a controller script that inherits from `OmidivComponent`.  
* Those components do things when certain events happen, such as restarting the audio when the restart event is triggered.

## OMIDIV Startup

The first scene you should see when opening the project is `#Loading` scene. It is the startup scene, and contains two objects. One, `SceneRegisterer`, has a single script which purpose is to look at all the scenes in the build settings, figure out which ones are midi visualizations, and add them to a list that is what shows when you click on the View menu in the client. The other, ImGui, is responsible for the entire UI. The ImGui object is set to persist across scenes. (Note that this object also has an inactive camera child object because the Dear ImGui script requires but curiously does not use it). When the loading scene has finished gathering all the scenes, it switches to the first scene, which will by default be the first valid scene in the build list (probably Standard3D). You can override this with a field on the `SceneRegisterer` object.  

## `ConfigTag`s and Config

Once the visualization scene is loaded, there will be a few objects in the scene, most of them prefabs. Some of them will have a specific value overridden on them: The `ConfigTag`. If this isn't unique, for example, if you changed the `s3d` tag on the Standard3D camera to `c3d` (whats used for Circle3D), then the camera's default position would be the same between scenes, which is probably not what you want to happen for something like a camera. On the other hand, some components do share config tags across scenes. Most (in fact, currently all) of these are because they don't save any config to a config file, but may be used if you have a component with global settings that you think should apply to all scenes it's in.  

The way Config works in OMIDIV isn't exactly a "global persistent settings". Well, you could use it as a form of global settings, but they aren't persistent, meaning they won't be saved and loaded when you close and open OMIDIV. They are only saved and loaded from the File menu, and the reason for this is that the Config was meant to be "per-midi", meaning something you would save alongside each midi you visualize so that you can easily recreate the visualization without having to remember all of your settings yourself.  
For persistent settings, use Unity's `PlayerPrefs` persistent small data class. See [`FFmpegWrapper2`'s config functions](https://github.com/TheGoldenProof/OMIDIV/blob/04668c57abd39a234b76f46a129f0be4ad2f0d13/Assets/Scripts/VideoExport/FFmpegWrapper2.cs#L237) for an example. That is used so that the recording settings are retained after closing OMIDIV.  

### How does the Config class actually work?

The config class is effectively a wrapper around a map that maps a string to an array of bytes with functions to write and read this map to and from a binary file. (Side note: config files are not transferable across systems with different endianness. Not that it matters, because OMIDIV only supports little endian systems because midi files are written in big-endian and reversed by the midi parser. Not that that matters either, because most processors are little-endian anyway, unless you're trying to run this on a spaceship.) The format for these binary files is relatively simple: first there's a byte with the length of any header information in bytes, which is currently only 1. The only byte in the header comes next, the config version, which is currently 2. That way OMIDIV can still read older versioned config files if this format should change. If this format should change, those two bytes are (probably) guaranteed to be first. Next is the map. For each thing in the map, the key is written with its length prepended ([see here](https://learn.microsoft.com/en-us/dotnet/api/system.io.binarywriter.write?view=net-8.0#system-io-binarywriter-write(system-string))) (also, the difference between config version 1 is that it used null-terminated strings. OMIDIV-CPP used this). After the config key is the value, also with its length prepended with an unsigned 4-byte integer just like the strings. And that's it.