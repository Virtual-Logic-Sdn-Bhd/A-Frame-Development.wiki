# Physics
This wiki is a guide for setting up the physics in the A-Frame, allowing more dynamic gameplay in the scene.

# A-Frame Physics System
[A-Frame Physics System](https://github.com/n5ro/aframe-physics-system?tab=readme-ov-file) is a JS Build which allow A-Frame to include a physics properties.

To implement the JS Build, include the script in the HTML:
```
<script src="https://cdn.jsdelivr.net/gh/n5ro/aframe-physics-system@v$npm_package_version/dist/aframe-physics-system.min.js"></script>
```

E.g. We can implement physics properties to the scene by adding `physics` component to the `a-scene`.
```
<a-scene physics>
   /...
</a-scene>
```


> [!IMPORTANT]
> Using `aframe-physics-system` will cause performance overhead, as calculating physics in web browser is not as effective as using Unity.

## Component
### `dynamic-body` and `static-body`

`dynamic-body` and `static-body` component are the components that define the body type of an entity to be a dynamic type or static type.

| Components | Description |
|-|-|
| `dynamic-body` | A free moving entity that have mass, collision, bounce, momentum and affected by gravity. |
| `static-body`  | A fixed-position or animated entity that unaffected by collision and gravity |

Each of the component have properties that can allow customization on the physics properties. Refer [here](https://github.com/n5ro/aframe-physics-system?tab=readme-ov-file#dynamic-body-and-static-body) for the full list.

### `shape`
`shape` component define the shape collider of an entity.

To define the shape of an entity, use the `shape` property in the `shape__<name>` component (The <name> could be any string).
```
<a-entity gltf-model="url(my-model.gltf)" body="type: dynamic" shape__main="shape: box"></a-entity>
```

> [!NOTE]
> An entity can have multiple `shape` component, as long as the <name> of the shape component is different.

There are also other property in the `shape` component to customize the shape. Refer [here](https://github.com/n5ro/aframe-physics-system?tab=readme-ov-file#shape) for the full list.


# Using Navigation Mesh
Using **navigation mesh** or **navmesh** allow entity to have an abstract data structure that limit moving spaces of other entity, i.e. a collider.

Navmesh is an effective approach for defining collision between entities and 3D Model or  limiting A-Frame world spaces.

To include a navmesh in A-Frame, it require two components:
1. A player entity with `movement-controls="constrainToNavMesh: true;"`
2. An entity with navmesh model in .glb or .gltf 2.0 format

## Player Entity
The player entity will have same attribute with a entity with movement control (see [here](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Control-Movement#controlling-movement-setup)), but it will require an additional settings, which is `constrainToNavMesh: true`.
```
<a-entity id="rig" movement-controls="constrainToNavMesh: true; controls: keyboard, touch, gamepad"></a-entity>
```

| Property | Description |
| --- | --- |
| `constraintToNavMesh` | Whether to use navigation system to clamp movement |

Set the property as `true` and the player movement will be constrained by any navmesh in the A-Frame

## Navmesh
To define an entity as navmesh, add `nav-mesh` component to an entity.
```
<a-entity nav-mesh position="0 0 0" gtlf-model="src: url(my-navmesh.gl')"></a-entity>
```
This would define the entity as a navmesh object, which act as a boundary for player entity.

### Creating / Finding 3D Model and Navmesh
There are several software that offers creation of navmesh and 3D Models, there are also places that provides 3D Models and its navmesh.
These are where we can create / find 3D Models and navmesh:

|<img src="https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/blob/c7c1b76b3d24807d51ef09ae278aca36819d1b33/assets/img/Navmesh-Software.JPG">|
| :---: |
|[source by aframe.io](https://aframe.io/docs/1.5.0/introduction/models.html#where-to-find-models)|

Create navmesh by creating a mesh plane, then modify the plane according to the 3D model.
|<img src="https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/blob/c7c1b76b3d24807d51ef09ae278aca36819d1b33/assets/img/Navmesh-Create.JPG" width="500">|
| :---: |
|*Left is the 3D Model ; Right is the navmesh* in Blender|

> [!TIP]
> To create an accurate navmesh, construct it along with the 3D Models, and export the navmesh as individual .glb/.gltf 2.0 file. This is to ensure the navmesh and 3D Model has the same position when imported into A-Frame. You could also adjust the position manually if required. <br/><br/>
> E.g. If the 3D Model have position (0, 10, 0) in the model making software, the navmesh should also be in position (0, 10, 0). <br/><br/>
> Or you could also include the navmesh as the child of the 3D Model entity. E.g.
> ```
> <a-entity gltf-model="src: url(my-model.glb)">
>   <a-entity nav-mesh visible="false" gltf-model="src: url(my-navmesh.glb)"></a-entity>
> </a-entity>
>```
> This allow the navmesh to follow the 3D Model, but the position for both file still have to be the same

### Using Navmesh
After having the 3D Model file and its navmesh file, we could include them into the A-Frame.

**3D Model file**
```
<a-entity gltf-model="src: url(my-model.glb)" position="0 0 0"></a-entity>
```
**Navmesh file**
```
<a-entity nav-mesh visible="false" gltf-model="src:url(my-navmesh.glb)" position="0 0 0"></a-entity>
```
> [!NOTE] 
> Their position have to be same, otherwise they will not align with each other, unless they have different position before exported. <br/><br/>
> Remember to set the property `contraintToNavMesh: true` in the `movement-controls` component in the player entity.