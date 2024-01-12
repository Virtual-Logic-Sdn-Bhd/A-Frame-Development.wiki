# Material
This wiki is a guide for using material in the A-Frame, allowing entity to have more appearance.

# Material component
`material` component is a component that gives appearance to an entity in A-Frame.

There are several ways to configure the material of an entity:
- Using built-in materials
- Using textures
- Using custom shader

There are several properties that can be customize in the `material` component, refer [here](https://aframe.io/docs/1.5.0/components/material.html#properties) for the full list.

## Built-in Materials
A-Frame included some built-in materials, which does not require any external import to define the material of an entity.

### `standard` and `flat` material
The `standard` and `flat` material are located in the `shader` property in the `material` component.

`standard` is the default material that uses the [THREE.MeshStandardMaterial](https://threejs.org/docs/#api/materials/MeshStandardMaterial). This property will uses the material that the entity currently have, but can be customized through various [property](https://aframe.io/docs/1.5.0/components/material.html#properties-1).

`flat` is the material that uses the [THREE.MeshBasicMaterial](https://threejs.org/docs/#api/materials/MeshBasicMaterial). `flat` material will not be affected by lighting in the scene, which is useful for images and videos. This material also has various [property](https://aframe.io/docs/1.5.0/components/material.html#properties-2) for customization.

## Texture
Texture are the uses of images or videos as the material.

To set an images or video as material, use the `src` property in the `material` component.
```
<!-- Using images -->
<a-entity material="src:url(my-image.png)"></a-entity>

<!-- Using videos -->
<a-box material="src:url(my-video.mp4)"></a-box>
```
For more information on customizing texture, refer [here](https://aframe.io/docs/1.5.0/components/material.html#textures).

## Custom Shader
A custom shader allow materials to have more appearance and effect.

To create a custom shader, use the `AFRAME.registerShader` handler in JavaScript.

There are two main way to create a custom shader in A-Frame:
- Using `registerShader` handler
- Using GLSL

### Using `registerShader` handler
`registerShader`, like `registerComponent`, has different methods that control the material lifecycle.

For example:
```
AFRAME.registerShader('my-shader', {
    schema: {
        color: {default: 'red'},
        wireframe: {default: false}
    }
});
```
For more methods and property in `registerShader`, refer [here](https://aframe.io/docs/1.5.0/components/material.html#register-a-custom-shader-material).

### Using GLSL
GLSL is the syntax to write shader. We can write GLSL shaders and apply it into A-Frame entities.

Using GLSL shader is like writing custom shader in Unity, which can be quite complicated at first.

For example:
```
FRAME.registerShader('grid-glitch', {
  schema: {
    color: {type: 'color', is: 'uniform'},
    timeMsec: {type: 'time', is: 'uniform'}
  },

  vertexShader: // String of GLSL shader,
  fragmentShader: // String of GLSL shader
});
```

For detailed implementation, refer [here](https://aframe.io/docs/1.5.0/components/material.html#example-glsl-and-shaders).

> [!NOTE]
> If using `registerShader` was not customizable enough (such as `registerShader` does not have `tick` method), we could use `registerComponent` instead. Refer [here](https://aframe.io/docs/1.5.0/components/material.html#using-a-custom-shader-and-component-together) for details.