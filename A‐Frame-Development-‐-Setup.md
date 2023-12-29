# A-Frame Setup
This wiki is a guide on how to setup the basic element of A-Frame in a website.

# Base Element Setup

To create a base environment for A-Frame, use `<a-scene>` inside the `<body>` tag.
```
<html>
    <head>
        <script src="https://aframe.io/releases/1.5.0/aframe.min.js"><script>
    </head>
    <body>
        <a-scene>
        </a-scene>
    </body>
</html>
```

Anything contain inside the `<a-scene>` tag will show up inside the A-Frame window.

Alternatively, use `<iframe>` tag to include another page that contain the A-Frame window. 
```
<html>
    <head>
        <script src="https://aframe.io/releases/1.5.0/aframe.min.js"><script>
    </head>
    <body>
       <iframe id="aframe" src="my_aframe.html" title="a-test"></iframe>
    </body>
</html>
```
This way the development of A-Frame can be done separately from the main page that contain other content.

# Entity Setup

Any object inside the `<a-scene>` tag are considered as A-Frame entities or known as `<a-entity>`. Every entity is **an object that can insert different kind of attributes to allow the object to behave accordingly**. E.g.
```
<a-scene>
    <a-entity camera position="0 1.6 0"></a-entity>
</a-scene>
```
This `<a-entity>` would act as a camera and have default vector 3D position of (0, 1.6, 0).

Other than the basic `<a-entity>`, there are also various primitives tag, these tag are **predefined tag** that act according to its name.

The full list of primitives can be viewed in [the official documentation](https://github.com/aframevr/aframe/tree/master/docs/primitives)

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
<a-entity id="rig" camera></a-entity>

<!-- Primitives tag -->
<a-camera id="rig"></a-camera> 
```

> [!NOTE]
> Any tag / element as children of the camera entity will follow the user perspectives, allowing addition of cursor, specific UI to be declared.
> ```
> <a-entity camera>
>   <!-- Any element that require to follow the user perspectives -->
> </a-entity>
>```

# Control Movement Setup
If there is no configuration on the movement control, the default movement that can be done is via WASD or arrow keyboard keys on desktop. However, HMD and touchscreen devices user can only perform 3DoF movement.

To allow movement for HMD and touchscreen devices, a `movement-control` attribute is required in one of the `<a-entity>`.
> [!NOTE]
> The `<a-entity>` with `movement-control` attribute will allow the entity to be controlled by user, therefore it should serve as a player entity just like player gameObject in Unity.

