# Physics
This wiki is a guide for setting up the physics in the A-Frame, allowing more dynamic gameplay in the scene.

# Physic Body
A-Frame support entities to have physics properties, such as collision, force, velocity, gravity, etc.

## Implementing Physics in A-Frame

# A-Frame Physics System
[A-Frame Physics System](https://github.com/n5ro/aframe-physics-system?tab=readme-ov-file) is a JS Build which allow A-Frame to include a physics properties.

To implement the JS Build, include the script in the HTML:
```
<script src="https://cdn.jsdelivr.net/gh/n5ro/aframe-physics-system@v$npm_package_version/dist/aframe-physics-system.min.js"></script>
```

> [!IMPORTANT]
> Using `aframe-physics-system` will cause performance overhead, as calculating physics in web browser is not as effective as using Unity.

# Using Navigation Mesh
Using **navigation mesh** or **navmesh** allow entity to have a abstract data structure that limit moving spaces of other entity, i.e. a collider.

Navmesh is an effective approach for defining collision between entities and 3D Model or  limiting A-Frame world spaces.

To include a navmesh in A-Frame, it require two components:
1. A player entity with `movement-controls="constrainToNavMesh: true;"`
2. An entity with navmesh model in .glb or .gltf 2.0 format



