# Camera
[Camera](https://aframe.io/docs/1.5.0/components/camera.html) is the basic element in A-Frame for user to **view the scene** and when controls component is added, **allow rotation and positioning** of the camera.

 By default, a camera with default value will be defined inside the A-Frame if it was not specified.
 ```
 <a-entity camera="active: true" look-controls wasd-controls position="0 1.6 0" data-aframe-default-camera></a-entity>
 ```

This camera has the following component:
1. [`looks-controls`](https://aframe.io/docs/1.5.0/components/look-controls.html)
    - Control the rotation of the camera
    - Desktop : Rotation using mouse click-drag
    - HMD : Rotation using HMD rotation
    - Touchscreen : Rotation using touch-drag or gyroscope tracking
2. [`wasd-controls`](https://aframe.io/docs/1.5.0/components/wasd-controls.html)
    - Control the movement of the camera
    - Desktop : Movement using WASD / arrow keyboard keys
    - HMD : No default control
    - Touchscreen : No default control

## Look Controls
`look-controls` component enable the camera to perform certain functionality:
| Property | Description | Parameters | 
| --- | --- | --- |
| `enabled` | Enable or Disable `look-controls` | `true` or `false` |
| `reverseMouseDrag` <br/> `reverseTouchDrag`| Normal or Reversed drag view | `true` or `false` |
| `mouseEnabled` <br/> `touchEnabled` | Enable or Disable mouse / touch control to move the camera | `true` or `false` |
| `pointerLockEnabled` | Hide the cursor when focusing on the scene | `true` or `false`| 
| `magicWindowTrackingEnabled` | Enable or Disable gyroscope camera tracking on mobile devices | `true` or `false` |

## WASD Controls
`wasd-controls` component enable the camera to perform certain functionality:
| Property | Description | Parameters |
| - | - | - |
| `acceleration` | How fast the entity accelerates when holding the keys. | numeric value |
| `adAxis`       | Axis that the `A` and `D` keys act upon. | `x`, `y` or `z` axis |
| `adInverted`   | Whether the axis that the `A` and `D` keys act upon are inverted. | `true` or `false` |
| `enabled`      | Whether the WASD controls are enabled. | `true` or `false` |
| `fly`          | Whether or not movement is restricted to the entity's initial plane. | `true` or `false` |
| `wsAxis`       | Axis that the `W` and `S` keys act upon. | `x`, `y` or `z` axis |
| `wsInverted`   | Whether the axis that the W and S keys act upon are inverted. | `true` or `false` |

## Custom Camera
To defined a custom camera, use the `camera` component and add it in the `<a-entity>` tag or use the primitives tag [`<a-camera>`](https://aframe.io/docs/1.5.0/primitives/a-camera.html#example). This allow the customization of camera, allowing adjustment of its properties, such as FOV, zoom, while also allow multiple camera at one scene.
```
<!-- Entity tag -->
<a-entity camera></a-entity>

<!-- Primitives tag -->
<a-camera></a-camera> 
```

`camera` and `a-camera` has the following property:
| Property | Description | Parameters |
| --- | --- | - |
| `active` | Set the current camera as active camera | `true` or `false` |
| `far` <br/> `near` | Set the view volume or frustum of the camera. | numeric value |
| `fov` | Field of view of camera (in degrees) | numeric value |
| `spectator` | Enable or Disable 3rd-Person View | `true` or `false`|
| `zoom` | Zoom factor of camera | numeric value |


> [!NOTE]
> Any tag as children of the camera entity will follow the user perspectives, allowing addition of cursor, specific UI to be declared.
> ```
> <a-entity camera>
>   <!-- Any element that require to follow the user perspectives -->
>   <a-cursor></a-cursor> <!-- Cursor Element -->
> </a-entity>
>```
