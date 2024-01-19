3D Model is one of the way to visualize an A-Frame entity.

# Importing 3D Model
As of A-Frame 1.5.0, there are two official ways to import 3D Models into A-Frame.
- Using `glTF 2.0. file`
- Using `.obj file` and `.mtl file`

## `glTF 2.0. file`
`gltf-model` component is a component that load 3D Model into A-Frame in `.glb / .gltf 2.0 format`

> [!IMPORTANT]
> [GL Transmission Format](https://www.khronos.org/gltf/) (glTF) is an extensible format for 3D assets that are efficient and interoperable in modern web technologies.
>
> glTF 2.0. is interoperable with web technologies, meaning it focus on transmission format, which is a simpler way to load 3D model into web browser. Therefore, glTF 2.0. works fairly well with A-Frame.

To use a `glTF 2.0.` 3D model, use the `gltf-model` component in one of the entity.
```
<a-entity gltf-model="url(my-model.gltf)"></a-entity>
```
Alternatively, use the `<a-gltf-model>` primitives tag.
```
<a-gltf-model src="my-model.gltf"></a-gltf-model>
```

If the glTF 2.0. 3D Model have animations, use the `animation-mixer` component along with the 3D model entity.
```
<a-entity gltf-model="url(my-model.gltf)" animation-mixer ></a-entity>
```
The `animation-mixer` component has various property that allow us to control and customize the animation, refer [here](https://github.com/c-frame/aframe-extras/tree/master/src/loaders#animation) for the full list of properties and events.

### Events
If there is an error in loading the glTF 2.0. 3D model, consider checking the events provided by the component.
| Events | Description |
|-|-|
| `model-loaded` | glTF model is loaded into the scene. |
| `model-error` | glTF model could not be loaded. |

If you encounter `model-error` events, you could try checking the [Model Not Loaded](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Issue-%E2%80%90-Model-Not-Loaded) issue in this documentation.

## `.obj file` and `.mtl file`
`obj-model` component is a component that load two items, a `.obj` model and a `.mtl` model

> [!IMPORTANT]
> [Wavefront .obj file](https://en.wikipedia.org/wiki/Wavefront_.obj_file) (`.obj file`) is a file format that simply represent the 3D geometry alone.
> 
> [Material Template Library](https://en.wikipedia.org/wiki/Wavefront_.obj_file#Material_template_library) or MTL file (`.mtl file`) is a file format that pair with `.obj file` that define the material / shading of the 3D model.

To use both `.obj file` and `.mtl file`, use the `obj-model` component.
```
<a-entity obj-model="obj: my-obj.obj; mtl: my-mtl.mtl"></a-entity>
```
Alternatively, use the `<a-obj-model>` primitives tag.
```
<a-obj-model src="my-obj.obj" mtl="my-mtl.mtl"></a-obj-model>
```

The `.obj file` does not have `animation-mixer` component.

## Other File Format
As of A-Frame 1.5.0, other 3D model file format such as `.json`, `.fbx`, `.dae`(COLLADA), `.ply` file format is not supported directly, they can be loaded into A-Frame by using the [A-Frame extras JS Build](https://github.com/c-frame/aframe-extras/tree/master/src/loaders) or convert the file format to `glTF 2.0.`.

# Important Note

- Whether to use a `.obj file` or a `glTF 2.0. file`, consider whether the 3D model require animation. If the 3D model have animation, use `.glTF 2.0. file`, otherwise `.obj file` can be considered but not recommended.
 
- Converting any other file format to `glTF 2.0. file` might result in distorted 3D model or unable to load 3D model.

- 3D Models usually are built with a large scale, if the 3D Model loaded is not large, try adjust the scale using the `scale` component.
```
<a-entity gltf-model="url(my-model.gltf)" scale="0.001 0.001 0.001"></a-entity>
```
- If loading the 3D model causes the web browser or A-Frame lagging or crashes, it might be due to large 3D model file size. If possible, try to compress the file size.
