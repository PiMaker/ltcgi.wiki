# Most important: Supported shaders!

Any object that is to *receive* light (i.e. the world around the video player) **must** use a supported shader.

[Check the README](https://github.com/PiMaker/ltcgi#supported-shaders) for the up-to-date list of shaders.

# Quick instructions:

![Instructional Poster](https://github.com/PiMaker/ltcgi/blob/main/Propaganda/Poster1_rotated.jpg?raw=true)

### In written form:

* Drag the prefab into your scene
* Optional: Set video render texture on the controller object (use [lox9973's VideoRT](https://drive.google.com/file/d/1XQBybXg2D87AueLI87UuujA3jDN4fU33/view) or similar for AVPro)
* Add LTCGI_Screen component to a quad or other MeshRenderer with 4 vertices
* Hit CTRL-S or use `Tools/LTCGI/Force Update` to update the editor representation
* Make sure you are using a supported shader! You should already see the light working in the editor if everything is set up correctly.
* Use GUI settings to configure your light
* **Read the rest of this wiki, especially the "Performance optimization" section!**
* Upload and test in-game

# Performance optimization

LTCGI is made with optimization in mind, and most defaults reflect that already. There are some things to keep in mind when using LTCGI however, to make sure your world runs as smooth as it can.

### Include/Exclude renderers

In general, disable LTCGI on materials that don't need it. That being said, especially if you have more than one screen, a huge performance boost can come from specifying which screens affect which renderers in your scene.

This works on a per-renderer basis and can be configured on a screen with the "Affected Renderers" setting. It is recommended to use "Only listed" mode and put any MeshRenderers that need light from this particular screen in the "Renderer List".

The default is "Distance", where only Renderers that are within a spherical radius around the center of the LTCGI_Screen are affected. Note that this detection happens at build-time, and will not update during runtime.

### Keep objects static

Moving objects incur a runtime overhead from the UdonSharp script. It's not a lot, but it is measureable, and gets worse the more shared materials or dynamic renderers are affected. If all screens in a world are marked as non-dynamic, the runtime overhead is 0 as the Udon component can disable itself after world loading.

# Advanced features

## UV mapping and Blender workarounds

UV mapping for textured lights is supported, however, it always assumes a rectangular shape. As an optimization, only the **top-left** and **bottom-right** vertices' UV coordinates are taking into account (these are enough to define a rectangle).

If you notice flipped UVs, especially on Blender imports, you can try enabling the "Flip UV" toggle on affected screens. This is a workaround, so if you know how to fix this proper, don't hesitate to let me know or send a PR!

## Shadowmap baking

Static, non-moving objects combined with non-moving screens allow for static shadowmap baking. Note that the screen being static during runtime is not technically a requirement, so for only slightly moving screens baking a shadow can still produce a somewhat convincing effect.

Any Scene can support up to three different shadowmap channels. These are configured on the LTCGI_Screen component, and can be "Red", "Green" or "Blue". Multiple screens can share a channel, which makes sense when they are grouped next to each other for example, or when they are far enough away that they won't reach the other place in the map.

This process supports Bakery, if you have it imported you will be asked if you want to use it when you click "Bake Shadowmap" on the controller object.

Note that this process will currently overwrite any existing lightmaps, so you'll have to rebake your normal lightmaps afterward. The LTCGI maps are copied away into `_pi_/_LTCGI/Generated/Lightmaps` and will not be overwritten by normal bakes, both Bakery or Unity default.

## Static textures

To use static textures, the controller needs to precompute some blurred LOD stages. This can be done automatically by assigning the static textures you want to use in the controller, and then clicking "Precompute Static Textures". **This needs to be done everytime a static texture changes!**

Note that all static textures in a Scene **must have the same size**!

The textures computed this way can then be selected via the texture index slider on LTCGI_Screen components. Note that index 0 will always refer to the realtime "Video Texture" set in the controller.

## Dynamic Renderers

The "Dynamic Renderers" setting on the controller defines MeshRenderer components that may change their material at runtime. By default, an optimization is enabled which makes the UdonSharp component operate on shared materials instead of individual renderers. But if the material on a renderer can change, it is necessary to use a MaterialPropertyBlock directly. If you change materials at runtime via a different script, you may need to include your MeshRenderer in this section.

## LTCGI_config

The `LTCGI_config.cginc` file contains global settings affecting all LTCGI shaders and materials in the world. These can be configured by hand or via the LTCGI Controller object. Most of these are for debugging, read the individual descriptions to find out more.

# UdonSharp API

There are several functions for runtime control available, all of them callable on the LTCGI_UdonAdapter instance. To use them, put a public property of type `LTCGI_UdonAdapter` in your script, and assign it the LTCGI_Controller game object (which will automatically contain the correct Udon script).

The first thing to do with the interface (preferrable in `Start`) is to get the index of the screen you want to access/modify. The index will act as a unique identifier. To do so, call:

```csharp
public int _GetIndex(GameObject screen);
```

with the GameObject that contains the LTCGI_Screen component. Note that for this to work, only one LTCGI_Screen component is allowed per GameObject.

With the index at hand, you can call the following functions:

```csharp
public Color _GetColor(int screen);
public void _SetColor(int screen, Color color);
public void _SetTexture(int screen, uint index);
```

`screen` parameters take the index retrieved before.

**NOTE:** The `color` parameter and returned color value may be in an unexpected color space. Use `Color.linear` and `Color.gamma` to convert them. Generally speaking, `_SetColor` takes `color.linear` if you want the reflected color to match the one put as `_Color` on an Unlit object such as a screen.

You can also change the global realtime video texture input at runtime with the following function:
```csharp
public void _SetVideoTexture(Texture texture);
```
Keep in mind that this operation is fairly expensive and should only be called when necessary.

# For shader authors

The recommended way to include LTCGI support in your shader is by including the `LTCGI.cginc` file in your shader from the import path of this prefab. I.e. do not copy the code and distribute it with your shader, but simply include it if it exists (you can check with the `LTCGI_INCLUDED` define in C#).

To have the controller recognize your shader as LTCGI compatible, you need to include a tag named `LTCGI` which can either have the value `ALWAYS` or the name of a shader property (I believe in upper-case only?) on which LTCGI support depends (e.g. a [Toggle] or [ToggleUI]).

See z3y's integration for a good example: https://github.com/z3y/shaders/commit/0ff546a874c6ab7dc12f5762f895f3cb76b8164e

Note that this method of distribution does not encumber your shader with any additional licenses.

## Amplify

There is an Amplify example available at `_pi_/_LTCGI/Shaders/Amplify/LTCGI_Amplify.shader`.  
You can open that file in Amplify Shader Editor to see how it is configured.

In general, the steps are:

* Configure the `#include` and custom tag

![Amplify Example 1](https://github.com/PiMaker/ltcgi/raw/main/Screenshots/amplify1.jpg)

* Add a `LTCGI_Contribution` node (under `Functions`) and connect it

![Amplify Example 3](https://github.com/PiMaker/ltcgi/raw/main/Screenshots/amplify3.jpg)  
Check the example linked above to see which parameter values are expected.