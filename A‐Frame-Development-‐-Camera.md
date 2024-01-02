# Camera Setup
[Camera](https://aframe.io/docs/1.5.0/components/camera.html) is the basic element in A-Frame for user to **view the scene** and when controls component is added, **allow rotation and positioning** of the camera.

 By default, a camera with default value will be defined inside the A-Frame if it was not specified.
 ```
 <a-entity camera="active: true" look-controls wasd-controls position="0 1.6 0" data-aframe-default-camera></a-entity>
 ```
This camera has the following attributes:
1. looks-controls
    - Desktop : Rotation using mouse movement
    - HMD : Rotation using HMD rotation
    - Touchscreen : Rotation using touch-drag or gyro sensor
2. wasd-controls
    - Desktop : Movement using WASD / arrow keyboard keys
    - HMD : No default control
    - Touchscreen : No default control

To defined a custom camera, use the `camera` attribute and add it in the `<a-entity>` or use the primitives tag [`<a-camera>`](https://aframe.io/docs/1.5.0/primitives/a-camera.html#example). This allow the customization of camera, allowing adjustment of its properties, such as FOV, zoom, while also allow multiple camera at one scene.
```
<!-- Entity tag -->
<a-entity camera></a-entity>

<!-- Primitives tag -->
<a-camera></a-camera> 
```

> [!NOTE]
> Any tag / element as children of the camera entity will follow the user perspectives, allowing addition of cursor, specific UI to be declared.
> ```
> <a-entity camera>
>   <!-- Any element that require to follow the user perspectives -->
> </a-entity>
>```
