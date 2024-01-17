# Controlling Movement Component
If there is no configuration on the movement control, the default movement that can be done is via WASD or arrow keyboard keys on desktop. However, HMD and touchscreen devices user can only perform [3DOF](https://en.wikipedia.org/wiki/Six_degrees_of_freedom) movement.

To allow movement for HMD and touchscreen devices, an extra JS Build is needed for the specific control needed:
- [keyboard-controls.js](https://github.com/c-frame/aframe-extras/blob/master/src/controls/keyboard-controls.js)
- [touch-controls.js](https://github.com/c-frame/aframe-extras/blob/master/src/controls/touch-controls.js)
- [gamepad-controls.js](https://github.com/c-frame/aframe-extras/blob/master/src/controls/gamepad-controls.js)
- [trackpad-controls.js](https://github.com/c-frame/aframe-extras/blob/master/src/controls/trackpad-controls.js)
- [checkpoint-controls.js](https://github.com/c-frame/aframe-extras/blob/master/src/controls/checkpoint-controls.js)
- [nipple-controls.js](https://github.com/c-frame/aframe-extras/blob/master/src/controls/nipple-controls.js)

Or just include the [aframe-extras](https://github.com/c-frame/aframe-extras) in the HTML file.
```
<script src="https://cdn.jsdelivr.net/gh/c-frame/aframe-extras@7.2.0/dist/aframe-extras.min.js"></script>
<!-- This version would only work for A-Frame 1.5.0 -->
```

Then, include a `movement-controls` component is required in one of the `<a-entity>` tag.
```
<a-entity id="rig" movement-controls></a-entity>
```

> [!NOTE]
> The `<a-entity>` with `movement-controls` component will allow the entity to be controlled by user, therefore it should serve as a player entity just like player gameObject in Unity.

There are various settings in the `movement-controls` component, which can be found in the A-Frame [controls](https://github.com/c-frame/aframe-extras/blob/master/src/controls/README.md) documentation. 

| Property | Description | Parameters |
|-|-|-|
| `enabled` | Enable or Disable `movement-controls` component | `true` or `false` |
| `controls` | An ordered list of control type | `keyboard`, `touch`, `gamepad`, `trackpad`, `checkpoint`, `nipple` |
| `speed` | Movement speed | numeric value |
| `fly` | Enable or Disable vertical movement | `true` or `false` |
| `constrainToNavMesh` | Enable or Disable navigation system | `true` or `false` |

For example, to allow user control movement using keyboard and touch screen, we could specify `keyboard, touch` parameters in the `controls` property of `movement-controls` component.
```
<a-entity id="rig" movement-controls="controls: keyboard, touch;"></a-entity>
```
> [!TIP]
> Since user perspective and control are parts of user entity, the camera should be included in the control movement element as a child element, allowing the entity to act as "player" entity. Separating them will cause the camera and the "player" entity act differently.
> ```
> <a-entity id="rig" movement-controls="controls: keyboard, touch, gamepad">
>       <a-entity camera></a-entity> 
> </a-entity>
> ```

## Keyboard, Touch, Gamepad and Trackpad Control
By default, `keyboard, touch, gamepad` controls are automatically included in the `movement-controls` component when it is added into an entity.

| Control Type | Function |
|:-:|-|
| `keyboard` | WASD / arrow keyboard keys control |
| `touch` | Touch screen to move forward |
| `gamepad` | Gamepad-based movement and rotation |
| `trackpad` | Trackpad-based movement |

These control have their own component which allow user to customize their property.
```
<a-entity id="rig" movement-controls="controls: keyboard, touch;" touch-controls="enabled: true;"></a-entity>
```

Unfortunately, the properties for each control component is not documented (as of this documentation). The only option is to inspect other developer examples or inspect the JS Build itself. Refer [here](#controlling-movement-component) for full list.


## Checkpoint and Nipple Control
`checkpoint` control is an in-built control that was not included by default with `movement-controls` component.

In A-Frame version 1.5.0, `nipple` control was an external control which utilise the [nipplejs](https://github.com/yoannmoinet/nipplejs) library.

| Component | Function |
|:-:|-|
| `checkpoint` | Moving using checkpoint (Something similar to Google Maps Street View) |
| `nipple` | Virtual Joystick for rotation and movement on touch devices. |

To customize the `checkpoint` and `nipple` control, use `checkpoint-controls` and `nipple-controls` component instead. 
```
<a-entity id="rig" movement-controls="controls: nipple, checkpoint" nipple-controls checkpoint-controls></a-entity>
```

### `checkpoint-controls`
| Property | Description | Parameters |
| - | - | - |
| `mode` | Define the movement of checkpoint | `teleport`: Instant Teleportation <br/> `animate`: Linear movement from current point to another |
| `animateSpeed` | The speed of `animate` mode | numeric value |

To determine what entity to be the checkpoint, use the `checkpoint` component
```
<a-entity checkpoint></a-entity>
```
Therefore, when a `movement-controls` entity click the `checkpoint` entity, the `movement-controls` entity will move to the `checkpoint` entity.

### `nipple-controls`
| Property | Description | Parameters |
|-|-|-|
| `mode` | The configuration of the virtual joystick | `static`, `semi`, `dyanamic` |
| `rotationSensitivity` | Sensitivity of the rotation | numeric value |
| `moveJoystickEnabled` | Enable or Disable joystick for movement | `true` or `false` |
| `lookJoystickEnabled` | Enable or Disable joystick for looking (camera rotation) | `true` or `false` |
| `sideMargin` | Joystick's x-axis margin | numeric value |
| `bottomMargin` | Joystick's bottom margin | numeric value |
| `moveJoystickPosition` | Position of joystick for movement | `left` or `right` |
| `lookJoystickPosition` | Position of joystick for looking | `left` or `right` |

# Customizing `movement-controls` component

`movement-controls` component also allow user to customize the movement using `registerComponent` method in JavaScript.

| Method | Description | Expected Return Value |
|-|-|-|
| `isVelocityActive()` | Whether current entity is moving, this method was required | `true` or `false` |
| `getVelocityDelta(deltaMS)` | Get the velocity of current entity in vector form | `THREE.Vector3` |
| `getPositionDelta(deltaMS)` | Get the position of current entity  in vector form| `THREE.Vector3` |

For example,
```
AFRAME.registerComponent('my-controls', {
  
  isVelocityActive: function() {
      return currentVelocity > 0.25;
  }, 
   
  getPositionDelta: function() {
      return new THREE.Vector3(1, 0, 0);
  }
});
```