# Physics
This wiki is a guide for setting up the physics in the A-Frame, allowing more dynamic gameplay in the scene.

# Physic Body
A-Frame support entities to have physics properties, such as collision, force, velocity, gravity, etc.

# A-Frame Physics System
[A-Frame Physics System](https://github.com/n5ro/aframe-physics-system?tab=readme-ov-file) is a JS Build which allow A-Frame to include a physics properties.

To implement the JS Build, include the script in the HTML:
```
<script src="https://cdn.jsdelivr.net/gh/n5ro/aframe-physics-system@v$npm_package_version/dist/aframe-physics-system.min.js"></script>
```

However, using `aframe-physics-system` will cause performance overhead, as calculating physics in web browser is not as effective as using Unity.

# 
