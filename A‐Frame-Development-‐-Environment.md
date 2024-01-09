# Environment
This wiki is the guide for setting up the environment of A-Frame, allowing the A-Frame to be more interesting.

## Environment Setup
Rather than a simple plain nothing, its best to make the environment more interesting or suitable to the topic of the A-Frame.

There are several ways to configure the environment:
- `a-sky` primitive
- 3D Model
- A-Frame Environment Component

### `a-sky` primitive
[`a-sky`](https://aframe.io/docs/1.5.0/primitives/a-sky.html) is a primitive tag in A-Frame that consists of a large sphere with a color or texture mapped inside.

There are different ways to use `a-sky`:

**Using equirectangular image / video as background**
Using a equirectangular image / video (or a 360-degree image / video) to wrap the sphere, allowing the sphere to present a visual environment.
```
<a-scene>
    <a-sky src="my-sky.png"></a-sky>
</a-scene>
```
> [!NOTE]
> For video, it is recommended to use [`a-videosphere`](https://aframe.io/docs/1.5.0/primitives/a-videosphere.html) instead as it attributes that allow customization of the video source.

**Using plain color as background**
Using plain color to wrap the sphere, thus the environment can be coated in a single color.
```
<a-scene>
    <a-sky color="blue"></a-sky>
</a-scene>
```
> [!NOTE]
> It is possible to use a gradient color as `a-sky` by using `AFRAME.registerShader` to create a custom shader. See [this forum](https://stackoverflow.com/questions/40454143/gradient-sky-in-a-frame) for guide.

### 3D Model
Using 3D Model as background allow the scene to be more interesting, as if the user is in a virtual spaces, and combining with `a-sky`, the scene can act like a game world.
```
<a-scene>
    <a-entity id="my-model" position="0 0 20" gltf-model="my-model.gltf"></a-entity>
</a-scene>
```

> [!IMPORTANT]
> There are several things that need to be mention when using 3D Model as environment.
> 1. The format suggested for the 3D Model are **.glb / .gltf 2.0**.
> 2. If the 3D model is too large or too small, try adjusting the `scale` attribute in the entity tag.
> 3. Using a 3D model will cause performance overhead on browsers and CPU, try to scale down the model or use a low polygon model.
> 4. To add collision to the model, add a [navigation mesh](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Physics#using-navigation-mesh) for the model.

### A-Frame Environment Component
> [!NOTE]
> This component will only work for A-Frame 1.3.0 or later.

[A-Frame Environment Component](https://github.com/supermedium/aframe-environment-component) is a JS Build that provides a simple way to setting up a basic environment for A-Frame.

To install the JS Build, include the script in the HTML:
```
<script src="https://unpkg.com/aframe-environment-component@1.3.3/dist/aframe-environment-component.min.js"></script>

```
Then, define an `a-entity` with the environment component, the component could also be include in the `a-scene` tag to reduce code complexity:
```
<a-entity environment></a-entity>
```
or
```
<a-scene environment></a-scene>
```

There are predefined presets included in the JS Build, to use them, use the `preset` property along with the preset environment's name.
```
<a-entity environment="preset" <preset's name>"></a-entity>
```
For full overview of the preset environment, refer [here](https://supermedium.github.io/aframe-environment-component/).

The component also allow custom environment by adjusting the properties of the `environment` component, refer [here](https://github.com/supermedium/aframe-environment-component?tab=readme-ov-file#parameters) on details of these properties.

> [!NOTE]
> - Using the A-Frame Environment Component will increase a small amount of computing time and file size.
> - The only property in the `environment` component that will affect the performance is `dressingAmount`, therefore its best to keep it as low as possible.
> - For detail in performance issue, refer [here](https://github.com/supermedium/aframe-environment-component?tab=readme-ov-file#performance).

## Lighting
Lighting in A-Frame allow entities to be illuminated by a light source, allowing the scene to have realism environment.

By default, A-Frame will include a default lighting, an ambient light and a directional light. The default lighting will be removed if another light source is included in the scene.
```
<a-entity light="type: ambient; color: #BBB"></a-entity>
<a-entity light="type: directional; color: #FFF; intensity: 0.6" position="-0.5 1 1"></a-entity>
```
or manually disable the lighting:
```
<a-scene light="defaultLightsEnabled: false">
  <!-- … -->
</a-scene>
```

To specify a light source, use the [`light`](https://aframe.io/docs/1.5.0/components/light.html) component or `a-light` primitive tag in the scene.
```
<!-- Entity tag -->
<a-entity light></a-entity>
<!-- Primitive tag -->
<a-light></a-light>
```

Any entity with `material` component without property `shader: flat` will be illuminated by light source.

### Properties of `light` Component
| Property | Description |
| --- | --- |
| `type` | The type of light |
| `color` | The color of light |
| `intensity` | The strength of light |

By default, the light will have `type: directional`, `color: #FFF` and `intensity: 1.0`.

### Type of Light
As of A-Frame 1.5.0, there are 6 type of light
| Type | Description |
| --- | --- | 
| `ambient` | Light that globally affect all entities | 
| `directional` | Light that illuminate a certain direction | 
| `hemisphere` | Light that act like `ambient` light, but with two different colors.  | 
| `point` | Light that are omni-directional and affect materials based on their position and distance |
| `spot` | Light that act like `point`, but are not omni-directional | 
| `probe` | Light that act like `ambient` light, but will color each angle differently based upon a spherical harmonic |

For more information and properties on how to customize the light, refer [here](https://aframe.io/docs/1.5.0/components/light.html#light-types).

### Casting Shadow
A-Frame supports realtime shadow rendering, which allow entities to cast shadow, adding realism and depth to the scene.

To allow a light source to cast shadow on entites, there are certain condition need to be met:
1. **Create at least one light source** with `castShadow: true` in the `light` component.
```
<a-scene>
  <a-entity light="type: ambient; intensity: 0.5;"></a-entity>
  <a-entity light="type: directional; castShadow: true; intensity: 0.4;" position="-5 3 1.5"></a-entity>
</a-scene
```
2. **Add the shadow component** to entity that require to cast or receive shadow. <br/>
`cast` : Allow entity to cast shadow to surrounding <br/>
`receive` : Allow entity to receive shadow casted by surrounding object
```
<a-gltf-model src="tree.gltf" shadow="cast: true"></a-gltf-model>
<a-circle id="ground" radius="10" rotation="-90 0 0" shadow="receive: true"></a-circle>
```

For more information on casting shadow, refer [here](https://aframe.io/docs/1.5.0/components/light.html#configuring-shadows).

> [!CAUTION]
> Adding any light source or shadow will increase performance demand and cause performance overhead, especially for mobile devices. 