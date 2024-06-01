# Installation

See the [releases](https://github.com/TheGoldenProof/OMIDIV/releases) page for the latest releases. There should be ZIPs and installers for Windows, which is currently the only supported platform.

# Application

## General UI Stuff

**Pressing F1 will toggle the UI.**  

When you run OMIDIV for the first time, you will see all the UI windows on top of each other. They can be dragged around, and their location will be remembered when you close OMIDIV. You can click the little arrow in the window's title to collapse the window.  
Note: Currently the sizing of UI elements can be strange. Sometimes they're cut off, or they may or may not resize consistently. Fixing this isn't a high priority as everything is usable, but may be done in the future.  
In the top left hand corner you will see the main menu bar with file options and view options, which switches the visualization.

Pressing F3 will show the following debug information in the bottom right corner (as well as some other stuff elsewhere):
* The TPS - Ticks per Second - This is based on the midi and the tempo, and is the number of midi clock ticks per second. The first number is the actual measured value, the second in parenthesis is the target.
* The UPS and FPS - Updates per Second and Frames per Second - These values should almost always be the same. If they are not, then likely FPS will be lower, meaning that framerate lag is being caused by graphics complexity and not program logic complexity.

## Keybinds

Keybinds may change depending on the visualization, but these should always be present:
* **Space**: Play/Pause
* **R**: Restart
* **F1**: Toggle GUI
* **F3**: Toggle Debug Info
* **F5**: Reload everything - Reloads the midi from memory and audio from disk, and reloads the visualization. Stops and Restarts Play.
* **F6**: Refresh MIDI - Reloads the visualization. Can be done while playing. Use this if "Auto-apply certain changes" is unchecked in the Misc Controls window.
* **F11**: Toggle Fullscreen

In addition, most visualizations will probably have these camera controls:
* **W/A/S/D/E/Q**: Moves the camera Left/Right/Forward/Backward/Up/Down
* **Arrow Keys**: Rotates the camera Left/Right/Up/Down. To rotate the camera around the direction its looking, use the Roll field in the camera window.

## Misc Controls

* **Auto-apply certain changes**  
This option is useful when working with very large midis or very complex visualizations that may take a long time to apply some options. Such as Black MIDIs with hundreds of thousands or millions of notes.  
With this checked, most, if not all changes in the MIDI Controls window will be applied when you change the values, or after a very small delay. If this is not checked, you will have to manually apply changes by pressing F6.  

The rest of the options aren't guaranteed to be part of every visualization, but currently are:
* **Lighting**  
Currently only the light direction can be changed, but other options may be easy to add on request.
  * **Direction**  
Here you can change the direction of the global directional light.
* **Bloom**  
Bloom makes bright things glow, which is seen when the notes play. See [the Unity documentation on bloom](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@16.0/manual/post-processing-bloom.html) for more info and pictures.
  * **Threshold**  
How bright something has to be to start glowing.
  * **Intensity**  
Once something does glow, how much should it glow based on its brightness.
  * **Scatter**  
The glow radius. How wide the glow will be. More scatter will also make the glow less intense.

## MIDI Controls

Here you will see controls specific to the visualization. The controls for each visualization can be found on their wiki pages.

* **Delay**  
This is the only option common to all visualizations. The delay, in milliseconds, of the midi. Can be positive or negative. Can also be changed while playing. Use this to precisely sync your visuals with the audio (you can also use the audio delay for that, but I prefer this), or add a playback delay or fast-forward.

## Audio Controls

* **Volume**  
The volume of the audio playback.
* **Delay**  
The delay of the audio, in milliseconds. Can be positive or negative. Can also be changed while playing. You can use this to sync your visuals with the audio, though i prefer the MIDI delay for that. You can also use it for a playback delay or fast-forward.

## Camera Controls

As of writing this, all visualizations use the same camera controls, however, its possible that other visualizations may have different controls or even multiple cameras and camera windows. I will go over the default 3D camera here.

* **Background Color**  
The color of the background. You can click the colored square for a color picker menu.
* **Position**  
The position of the camera. Pressing the **Set as default** button will set the camera's current position as the place to return to when restarting.
* **Orientation**  
The orientation of the camera. Pressing the **Set as default** button will set the camera's current orientation as the place to return to when restarting.

## Video Recorder

OMIDIV has a video export feature that produces lagless videos of your visualization at whatever (reasonable) framerate.

It uses FFmpeg to do this, and due to licensing reasons, the FFmpeg executable is not included, and can be obtained by following links [here](https://ffmpeg.org/download.html). It's surprisingly not straightforward, so heres some brief instructions for Windows users: go to the gyan.dev link, scroll down to the "release builds" section, and click "ffmpeg-release-essentials.zip" or (.7z if you have 7zip). From the downloaded file, you will need `ffmpeg.exe` inside the `bin` folder.

**If you have not set up FFmpeg**, the Video Recorder window will say `FFmpeg executable not found.` in red text. There will be some instructions below on where to put the executable. There is an `Open that folder` button that will open the folder where you need to put the executable. On windows, that means put `ffmpeg.exe` in that folder. Once it is in the folder, click `Refresh`. The Video Recorder window should now look different.

**The Video Recorder WILL record the UI!!**. It is recommended to toggle the UI off by pressing F1 before recording.

* **Record on play**  
If checked, OMIDIV will play in recording mode. Starting playback with space will start the recording, and stopping playback will also stop the recording. Currently, audio is not recorded, but is a planned feature.  
The playback may look strange, but that is because the playback moves to the next video frame as soon as the previous has been rendered, instead of matching your monitors framerate as usual. In most cases, that will mean the playback looks faster (with short pauses as ffmpeg processes groups of frames at a time).  
I hope to replace this checkbox with a button that will automatically play and stop the recording, because stopping the recording at the correct time can be difficult if the recording playback is really fast.
* **Auto-hide UI**  
Automatically disables the UI when playback starts while recording. This option will probably be removed since its still visible for the first frame of the recording.
* **Save Folder**  
This is the folder that videos will be saved to. Defaults to an OMIDIV subfolder of your video library.
* **Framerate**  
The framerate that the video will be recorded at. Currently only supports whole number framerates. (I believe ffmpeg has support for fractional and decimal framerates, as well as some keywords like `ntsc` and `ntsc_film` for drop-frame framerates. Those may be supported in future versions.)
* **Advanced**  
  * **Recording file extension**  
Make sure this file extension is compatible with the **Encoding codec**.
  * **Output scale**  
Scales the video output. Can speed up rendering time if the output size is smaller (scale is less than 1). 0.5 will create a video with a resolution of half the window resolution, etc.
  * **Encoding Codec**  
The video codec ffmpeg uses to encode the video. What codecs are available depends on your ffmpeg binary. Make sure that your file extension supports the codec. By default, this is `libx264`. I think most ffmpeg executables come with `libx265` for encoding HEVC video as well. Use the command `ffmpeg -encoders` to see a list of encoders that your executable has.
  * **Encoding CRF**  
Put simply: smaller number means higher quality and faster encoding but bigger file size. Bigger number means lower quality, slower encoding, and smaller file size. See [this part of the ffmpeg wiki](https://trac.ffmpeg.org/wiki/Encode/H.264#a1.ChooseaCRFvalue) for what numbers to use. Default is 20.
  * **Encoding preset**  
Similar to CRF except it doesn't effect the quality (i think?). Faster presets yield larger files with faster encoding times, while slower presets give smaller files with slower encoding. See [this part of the ffmpeg wiki](https://trac.ffmpeg.org/wiki/Encode/H.264#Preset) for a list of presets. If you know how to use ffmpeg, you can also re-encode your video afterwards with a slower preset to reduce the filesize.
  * **Super Advanced**  
    * **Encoding command**  
All of the options above are plugged into this command that ffmpeg is run with. Only mess with this if you really know what you're doing. Some parts of this need to not change, such as anything that says `rawvideo` because that has to do with how OMIDIV sends FFMPEG frame data. Also `-pix_fmt argb`, because that is the pixel format that OMIDIV produces to feed to ffmpeg (that said, if you want to have some fun, you can try replacing this with other 32-bits-per-pixel formats to see what happens when ffmpeg reinterprets argb data as something else). Another one that shouldn't be changed is `-vf "vflip"` unless you want the video to be upside down.  
If you're advanced enough to be messing with this, you can probably figure out that things between the percent signs are replaced with their respective values. the `%video_size%` argument contains the calculated output size, in the format `1920x1080`. The `%outfile%` argument contains the filename and full path of the output file, minus the extension.  
**Reset** resets the encoding command to its default value in case you change it. As of writing, this is the default value:  
`-loglevel error -f rawvideo -vcodec rawvideo -framerate %framerate% -pix_fmt argb -s %video_size% -i - -vf "vflip" -pix_fmt %pix_fmt% -c:v %vcodec% -crf %crf% "%outfile%.%file_ext%"`  
Lastly, I'm aware that editing this is a pain both because of the way the UI library (DearImGui) handles multiline textboxes (it doesnt) and the fact that it doesn't block your input from the rest of OMIDIV (so typing a space will also start playing... yeah its bad), which is a bug in the the way the UI library interacts with Unity. I recommend copying the command to some text field in some other program and editing it there, then copying it back.

# Visualizations

Visualizations can be switched from the View menu at the top.

## Standard 3D

The standard 3D visualization you'll have seen in programs like MidiTrail.  
Most of the input fields accept negative values, leading to fun effects. For example, you can invert the entire pitch range with a negative Height and Vertical Spacing. Combine that with a 270 degree camera roll for a piano-from-above type view.

### Midi Controls

* **Played Note Alpha**  
Once a note has finished playing, it will become mostly transparent. This is how transparent. 0 will make the notes completely disappear after being played, while 1 will make them look the same as unplayed notes.
* **Track Depth Spacing**  
The amount of spacing between different midi tracks. This can be negative. 
* **Tracks**  
Here you can reorder, disable, and change options for individual tracks. Some options here will be track-specific overrides for options found in **Note Options**.
  * **Track Color**  
Change the color of the track.
  * **Length Factor** and **Note Sides**  
See **Note Options** below.
  * **Pitch offset**  
Allows you to vertically shift the notes in a track. Can be useful if a lot of tracks play in the same octave.
* **Note Options**  
These options affect the way the notes look. Some of these options can be overriden per track in the track menu. **Changing the option here will reset any overrides in the track menu!** This behavior will likely be changed in the future so that changing the note options only changes tracks which have the same value, keeping overriden individual track options the same.  
  * **Velocity Intensity**  
How much the note's velocity affects the brightness of the color of the note. 1 means that a note of velocity 1 will be black and velocity 127 will be the track color, 0 means the notes will always be the track color regardless of velocity.
  * **Note Sides**  
Makes the notes triangles, or pentagons, or anything up to an octagon. **Changing this will overwrite individual track settings**.
  * **Note Rotation**  
Rotates the note shapes.
  * **Height**  
The cross-sectional size of a note. This is going to be changed to `Size`.
  * **Length Factor**  
Horizontally scales notes and playspeed to match. For example, increasing this will make your playback look faster.
  * **Horizontal Spacing**  
How much space is added between notes, so that notes that are immediately next to each other don't just look like one long note.
  * **Vertical Spacing**  
The amount of space between notes of consecutive pitches.

## Circle 3D

Notes are placed radially instead of vertically like in Standard 3D. The radius is based on the track number, while the arc spacing between notes is based on the range of the notes within the track.  

Recommended camera settings for this are a default position of (-8, 0, 0) and an orientation of (0, 90, 0). This will be made the default default settings in the future.

### Midi Controls

* **Played Note Alpha**  
Once a note has finished playing, it will become mostly transparent. This is how transparent. 0 will make the notes completely disappear after being played, while 1 will make them look the same as unplayed notes.
* **Track Start Radius**  
The radius of the first track.
* **Track Radius Delta**  
The difference in radius between tracks. Positive numbers make tracks go outward, while negative numbers make tracks go inward.
* **Angle Offset**  
Rotates the entire visualization.
* **Tracks**  
Here you can reorder, disable, and change options for individual tracks. Some options here will be track-specific overrides for options found in **Note Options**.
  * **Track Color**  
Change the color of the track.
  * **Length Factor** and **Note Sides**  
See **Note Options** below.
  * **Angle Offset**  
Rotates the track.
* **Note Options**  
These options affect the way the notes look. Some of these options can be overriden per track in the track menu. **Changing the option here will reset any overrides in the track menu!** This behavior will likely be changed in the future so that changing the note options only changes tracks which have the same value, keeping overriden individual track options the same.  
  * **Velocity Intensity**  
How much the note's velocity affects the brightness of the color of the note. 1 means that a note of velocity 1 will be black and velocity 127 will be the track color, 0 means the notes will always be the track color regardless of velocity.
  * **Note Sides**  
Makes the notes triangles, or pentagons, or anything up to an octagon. **Changing this will overwrite individual track settings**.
  * **Note Rotation**  
Rotates the note shapes.
  * **Height**  
The cross-sectional size of a note. This is going to be changed to `Size`.
  * **Length Factor**  
Horizontally scales notes and playspeed to match. For example, increasing this will make your playback look faster.
  * **Horizontal Spacing**  
How much space is added between notes, so that notes that are immediately next to each other don't just look like one long note.

## Circle 2D

Each pitch used in each track is represented by a shape. Those shapes are arranged in a circle like in Circle 3D. When that pitch is played, the shape lights up.

### MIDI Controls

* **Track Start Radius**  
The radius of the first track.
* **Track Radius Delta**  
The difference in radius between tracks. Positive numbers make tracks go outward, while negative numbers make tracks go inward.
* **Angle Range**  
The range of the arc that the notes form. 360 makes the notes form a circle, 180 makes them form a half-circle that will probably look like a rainbow if you use the default colors. See also **Align Ends**.
* **Angle Offset**  
Rotates the entire visualization.
* **Align Ends**
Adjusts the way the angle between notes for each track is calculated. When checked, the highest note in the track will be at **Angle Range** degrees. If your **Angle Range** is 360, you probably want this disabled, and if its not 360, you probably want this enabled.
* **Tracks**  
Here you can reorder, disable, and change options for individual tracks. Some options here will be track-specific overrides for options found in **Note Options**.
  * **Track Color**  
Change the color of the track.
  * **Angle Offset**  
Rotates the track.
  * **Angle Range**
See **Angle Range** above. To-do: add an **Align Ends** option here.
  * **Note Sides**  
See **Note Options** below.
* **Note Options**  
These options affect the way the notes look. Some of these options can be overriden per track in the track menu. **Changing the option here will reset any overrides in the track menu!** This behavior will likely be changed in the future so that changing the note options only changes tracks which have the same value, keeping overriden individual track options the same.  
  * **Velocity Intensity**  
How much the note's velocity affects the brightness of the color of the note. 1 means that a note of velocity 1 will be the inactive note color when played and velocity 127 will be full brightness when played, 0 means the notes will always be the full brightness regardless of velocity.
  * **Note Sides**  
Makes the notes triangles, or pentagons, or anything up to an octagon. **Changing this will overwrite individual track settings**.
  * **Note Rotation**  
Rotates the note shapes.
  * **Note Size**  
The size of a note.
  * **Note Alpha**  
The opacity of inactive notes.
  * **Fade Time**  
After a note is no longer being played, it will fade out instead of immediately deactivating.
