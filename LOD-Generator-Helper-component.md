## About

The **LOD Generator Helper** component is there to make it possible for you to easily generate [LODs](https://docs.unity3d.com/Manual/LevelOfDetail.html) for *game objects* in Unity without writing any code.

It works by collecting all the meshes in mesh renderers and mesh filters on the same *game object* or any child object where the component is attached, then potentially combines them into a single mesh and reduces the triangle count in different levels and automatically creating a [LOD Group component](https://docs.unity3d.com/Manual/class-LODGroup.html) already setup based on your settings on the **LOD Generator Helper** component.

The examples shown below make use of a free asset on the Unity Asset store: https://assetstore.unity.com/packages/3d/characters/humanoids/sci-fi/free-biomechanical-mutant-166330

## Add the component to a Game Object

First select the *game object* that you wish to generate LODs for (please note that this can both be an object in the scene as well as a prefab) and then add the `LOD Generator Helper` component in the inspector:\
![Add LOD Generator Helper component](images/lod_generator_helper_add1.jpg)

You should now see something like this in your inspector:
![Resulting component](images/lod_generator_helper_add2.jpg)

## Settings

| Setting | Description |
| ------------- | ------------- |
| Fade Mode | This will be applied to the resulting LOD Group component. Read more [here](https://docs.unity3d.com/Manual/class-LODGroup.html#transitions). |
| Auto Collect Renderers | If renderers should be automatically collected, otherwise you will have to manually specify them for each LOD level. |
| [Simplification Options](#simplification-options) | The options used for the actual mesh simplification. |
| Override Save Assets Path | Enabling this override will let you control where the automatically generated assets are saved within your project. The default path will be `Assets/UMS_LODs/{gameObjectName}/{rendererName}`. |
| [Levels](#lod-level) | These are the LOD levels that you wish to create. Typically the first level is original quality (100%) and each level below reduces the quality for a more optimal rendering on distances. |

### Simplification Options

| Setting | Description |
| ------------- | ------------- |
| Preserve Border Edges | If border edges should be preserved, essentially the edges that do not share two triangles. Enabling this prevents simplification, and might result in poor mesh simplification, but it could also prevent holes that might otherwise appear or weird border artifacts. Prefer to enable smart linking instead. |
| Preserve UV Seam Edges | If UV seam edges should be preserved, these are essentially smart linked edges that contain differences in their UV coordinates. Enabling this prevents simplification, and might result in poor mesh simplification, but it could also prevent simplification issues around UV-seams making an improved visual result. Only works with smart linking enabled. |
| Preserve UV Foldover Edges | If UV foldover edges should be preserved, these are essentially smart linked edges that contain identical UV coordinates. Enabling this prevents simplification, and might result in poor mesh simplification, but it could also prevent simplification issues around UV-seams making an improved visual result. Only works with smart linking enabled. |
| Preserve Surface Curvature | If surface curvature should be preserved. Will make the simplification slightly more expensive but will try to preserve the surface curvature much better. |
| Enable Smart Link | If smart linking should enabled. Smart linking is when two triangle edges aren't linked through the mesh indices, but are located at the same 3D location. Smart linking can find these edges and link them together to prevent holes that would otherwise appear. Enabling this makes the simplification more expensive, but is still recommended for most meshes. |
| Vertex Link Distance | The vertex link distance when smart linking is enabled. This value should be kept very small, but could be increased for large scale meshes that require it. This distance is used when searching for vertices to link together, where this is the maximum distance to consider them at the same 3D location. |
| Max Iteration Count | The maximum iteration count for the mesh simplification. Reducing this could (not guaranteed) make the simplification faster, but it could also reduce the resulting quality. See this value more as a prevention of never ending simplification where it simply is unable to find more edges to collapse. |
| Agressiveness | The agressiveness of the mesh simplification. You could experiment with this value if you find your simplification being very ineffective. |
| Manual UV Component Count | If you prefer to manually set the UV component count, rather than it being detected automatically. |
| UV Component Count | The UV component count to use, if manual count is enabled. |

### LOD Level

| Setting | Description |
| ------------- | ------------- |
| Screen Relative Transition Height | The screen relative height to use for the transition (0-1). |
| Quality | The quality relative to the original mesh in percentage (0-1). Imagine the number of triangles multiplied with this percentage. |
| Combine Meshes | If all meshes should be combined as much as possible to reduce the number of draw calls. |
| Combine Sub Meshes | If all sub-meshes should be combined into one, further reducing the number of draw calls. **Important:** This is actually not yet supported. |
| Skin Quality | The quality of the skinning, with the possibility of reducing the number of bones used for animating the mesh. Optimizing rendering slightly. |
| Shadow Casting Mode | The shadow casting mode of the created LOD renderer. Disabling shadows on the lowest LOD levels are recommended to increase performance. |
| Receive Shadows | If the renderer can receive shadows. Disabling shadow receiving is recommended on the lowest LOD levels to increase performance. |
| Motion Vector Generation Mode | The motion vector generation mode of the created renderer. You can read more about this [here](https://docs.unity3d.com/2021.1/Documentation/ScriptReference/Renderer-motionVectorGenerationMode.html). |
| Skinned Motion Vectors | If skinned motion vectors should be enabled for the created renderer. |
| Light Probe Usage | Specifies the light probe usage for the created renderer. You can read more about this [here](https://docs.unity3d.com/2021.1/Documentation/ScriptReference/Rendering.LightProbeUsage.html). |
| Reflection Probe Usage | Specifies the reflection probe usage for the created renderer. You can read more about this [here](https://docs.unity3d.com/2021.1/Documentation/ScriptReference/Rendering.ReflectionProbeUsage.html). |
