# Overview

In this development guide, I will try to go into detail about how each part of OMIDIV works, so that you can understand how to modify it. However, I know that sometimes its not easy to pull all the relevant information together like that, so I will structure it like so: There will be some how-to guides that will walk you through the basic features of the Unity project, then some other guides that will go more depth into some components, like the recording system.  
Additionally, most scripts should be decently documented.  

This guide assumes you have knowledge of Unity and Dear ImGui.

## Setup
Setup instructions are to-do. I haven't tried cloning the repository yet, but it should be as simple as installing Unity editor and cloning the repo and adding it to Unity Hub. I occasionally update the editor version. Currently, the Unity version is 2023.2.20f1. In the event that the setup is not straightforward and you have errors, make an issue and I will start looking into it.

## OMIDIV Structural Overview

In general, OMIDIV works like this:  
* Each visualization is a Unity scene, and will be the only loaded scene at a time.  
* Most scripts inherit from the `OmidivComponent` object, which provides overrideable methods that are subscribed to certain events, much like Unity messages. See TODO_OMIDIV_COMPONENT_DOCUMENTATION for more info.  
* The component responsible for creating the visuals inherits from `MidiScene`, and there should only be one per scene. See TODO_MIDISCENE_DOCUMENTATION for more info.  
* The component that inherits from `MidiScene` will probably be on an object called `MIDI` and will probably make its visuals as child objects of that object.  
* There are also a number of other objects in the scene, most of which will be prefabs, containing something that affects the world (like a light, an audio source, a camera, etc.) and a controller script that inherits from `OmidivComponent`.

## Unity Project Walkthrough

The first scene you should see when opening the project is `#Loading` scene. It is the startup scene, and contains two objects. One, SceneRegisterer, has a single script which purpose is to look at all the scenes in the build settings, figure out which ones are midi visualizations, and add them to a list that is what shows when you click on the View menu in the client. The other, ImGui, is responsible for the entire UI. The ImGui object is set to persist across scenes. (Note that this object also has an inactive camera child object because the Dear ImGui script requires but curiously does not use it).