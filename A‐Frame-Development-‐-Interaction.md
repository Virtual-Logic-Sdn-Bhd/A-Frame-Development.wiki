# Interaction Setup

Interaction in A-Frame allow users to interact with A-Frame entity, there are 2 component required to allow interaction:
- Event Listening Entity
- Event Starting Entity

# Event Listening Entity

Event Listening Entity are entity that has an Event Listener to trigger a specific event.

There are several ways to make an Event Listener in an A-Frame entity:
1. Using JavaScript / jQuery add event listener method
2. Using A-Frame event-set-component
3. Using A-Frame `registerComponent` method in JavaScript

> [!NOTE]
> Using **JavaScript / jQuery** and **Event Set Component** can only handle simple interactions, 
> if a more complex interactions is required use **[`registerComponent`](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/_new#a-frame-registercomponent)**


## JavaScript / jQuery Event Listener Method

Using the default `addEventListener` method to an A-Frame entity.

Suppose the A-Frame contain a `<a-box>` entity:
```
<a-box id="my-box" position="0 0 0" color="red"></a-box>
```

To add an event listener to the `<a-box>` tag:<br/>
**JavaScript**
```
document.getElementById('my-box').addEventListener('click', function (evt) => {
    // Specific Event
})
```
or using inline JavaScript
```
<a-box id="my-box" position="0 0 0" color="red" onclick="//Specific Event"></a-box>
```
**jQuery**
```
$('#my-box').on('click', () => {
    // Specific Event
});
```
Other type of event can be referred [here](https://www.w3schools.com/jsref/dom_obj_event.asp)

## Event Set Component

[Event Set Component](https://github.com/supermedium/superframe/tree/master/components/event-set) is an A-Frame component used to register an event listener to an object that allow changing its properties.

To use the event set component, first we need to include the corresponding JS Build (for A-Frame version 1.5.0):
```
<script src="https://unpkg.com/aframe-event-set-component@3.0.3/dist/aframe-event-set-component.min.js"></script>
```

Then, specify the event set in the A-Frame entity that require an event listener using `event-set__{EVENT_NAME}` component . The `EVENT_NAME` can be a predefined name or a custom name.

We could use the predefined event, such as `click`, `mouseenter`, `mouseleave`, etc. to trigger an event:
```
<a-box event-set__click="material.color: red; scale: 2 2 2"></a-box>
```
Alternatively, we could also use a custom name and define the event inside the component
```
<a-box event-set__myEvent="_event: click; material.color: red; scale: 2 2 2"></a-box>
```
For other event, refer [here](https://www.w3schools.com/jsref/dom_obj_event.asp).

Other Attribute for `event-set` component:
| Attribute Name | Attribute Property | Parameters
| --- | --- | - |
| `_event` | The name for the event | DOM events name |
| `_target` | The target(s) for the event | entities' id or class name |
| `_delay` | The time delay to start the event in milliseconds(ms) | numeric value |


## A-Frame `registerComponent` Method

`registerComponent` method is used to register a custom component in A-Frame.

To create a custom component:
```
AFRAME.registerComponent('my_component',{

    schema: {
        // Object that describe the properties of the component
    }

    init: function() {
        // This method will be called when the component is initialized
    }

    update: function() {
        // This method will be called when the component is initialized or its attribute is modified via `setAttribute` method
    }

    remove: function() {
        // This method will be called when the component is removed from an entity via `removeAttribute` method
    }

    // And many more...
})
```
There are also multiple handlers that control the lifecycle of the component, some of them works similarly to Unity `Start` and `Update` methods. Refer [here](https://aframe.io/docs/1.5.0/core/component.html#definition-lifecycle-handler-methods) for the overview of the methods

For example, to create a component that will change color when hovered:
```
AFRAME.registerComponent('change-color-on-hover',{
    schema: {
        color: {default: '#000'},
        size: {type: 'int', default: 1}
    }

    init: function() {
        var data = this.data; // Get the data in the component, if any
        var el = this.el; // element tag
        var defaultColor = el.getAttribute('material').color; // Get the current entity's color

        el.addEventListener('mouseenter', function() {
            if (data.color) {
                el.setAttribute('color', data.color) // Change entity to the color written in the component, if available
            }
        })

        el.addEventListener('mouseleave', function() {
            el.setAttribute('color', defaultColor) // Change entity back to default color
        })
    }

})
```
Then apply the component to an A-Frame entity:
```
<a-box change-color-on-hover="color: red" color="blue"></a-box>
```
Therefore, when the `<a-box>` is hovered, its colour will change from blue to red and vice versa.

For more details on writing a component refer to [Register a Component](https://aframe.io/docs/1.5.0/core/component.html#register-a-component) and [Writing a Component](https://aframe.io/docs/1.5.0/introduction/writing-a-component.html) documentation.

# Event Starting Entity

Event Starting Entity is the entity that start an event by interacting with event listener entity. These include:
- pointing devices on desktop
- HMD Controller
- Touch Screen on mobile devices

The configuration for the event starting entity for each devices are different.

## Desktop 
There are two ways to set an event starting entity in desktop mode:
- Using a cursor entity
- Using `rayOrigin` in `cursor` component

### Cursor Entity
Define a `cursor` component entity inside the camera (since it require to follow the camera):
```
<!-- Entity Tag -->
<a-entity camera>
    <a-entity cursor></a-entity>
</a-entity>

<!-- Primitive Tag -->
<a-camera>
    <a-cursor></a-cursor>
</a-camera>
```
When user uses left click (or a defined keys), any event listener that has 'click' event will initiate an event.

### RayOrigin as Cursor
Define the `rayOrigin` property as `mouse` in the `cursor` component:
```
<a-entity camera>
    <a-entity cursor="rayOrigin: mouse;"></a-entity>
</a-entity>
```
This would allow both the `cursor` component entity and the cursor on desktop to work as an event starting entity.

> [!TIP]
> For better user experience, set the `pointerLockEnabled` property as `true` in the `look-controls` component.
> ```
> <a-entity look-controls="pointerLockEnabled: true;"></a-entity>
> ```
> This allow user to move the view using mouse movement instead of click and drag the mouse, it's like playing FPS game.

## Head Mounted Devices 
There are two ways to set an event starting entity in HMD mode:
- Using a cursor entity
- Using `laser-controls` component

### Cursor Entity
Same as using [cursor entity at desktop mode](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Interaction/_edit#cursor-entity), just instead of left click, it uses HMD controller trigger button.

### `laser-controls` Component
[`laser-controls`](https://aframe.io/docs/1.5.0/components/laser-controls.html) component provides tracked controls with a laser or ray cursor to allow interactions using HMD controllers.

To define a `laser-controls` entity, place the entity with `laser-controls` component inside the [player entity](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Control-Movement#controlling-movement-setup) (since the laser control follow the camera):
```
<a-entity id="rig" movement-control="controls: keyboard, touch, gamepad">
      <a-entity camera></a-entity>
      <a-entity laser-controls="hand: left"></a-entity>
</a-entity>
```
Then define a `raycaster` component into the entity with `laser-controls` component with `showLine` property as `true`
```
<a-entity id="rig" movement-control="controls: keyboard, touch, gamepad">
      <a-entity camera></a-entity>
      <a-entity laser-controls="hand: left" raycaster="showLine: true;"></a-entity>
</a-entity>
```

The `laser-controls` component are built on top of some of the `controls` component:
- [`vive-controls`](https://aframe.io/docs/1.5.0/components/vive-controls.html)
- [`oculus-touch-controls`](https://aframe.io/docs/1.5.0/components/oculus-touch-controls.html)
- [`windows-motion-controls`](https://aframe.io/docs/1.5.0/components/windows-motion-controls.html)

There are several properties in the `laser-controls` component:
| Property | Description | Parameters
| --- | --- | - |
| `hand` | Controlled by **left** or **right** controller | `left` or `right` |
| `model` | Model for the `laser-controls` entity | model name or mixin id |
| `defaultModelColor` | Color for the default controller model | string, hex-color, rgba color, hsl color |



## Mobile Devices
Mobile devices uses screen touching as interaction by default, and other interaction method might not be effective in mobile view due to its limited screen size and A-Frame high performance demand.

One possible solution is to implement interaction in mobile devices is to use gaze-based interaction.

### Gaze-Based Interaction

Gaze-Based Interaction require a special cursor known as **Fuse-Based Cursor** or **Gaze-Based Cursor** which is a cursor that will initiate event when user stare at certain entity for a set amount of time.

> [!NOTE]
> Gaze-Based Interaction can also be applied on desktop and HMD mode. 

To implement a Fuse-Based Cursor, use the `fuse` property and `fuseTimeout` property in `cursor` component:
| Property | Description | Parameters
| --- | --- | - |
| `fuse` | Fuse-Based Cursor or Normal Cursor | `true` or `false` |
| `fuseTimeout` | Time in milliseconds(ms) to trigger a fuse-based click | numeric value |
```
<a-camera>
    <a-entity cursor="fuse: true; fuseTimeout: 1500;"></a-entity>
    <!-- A fuse-based click will trigger after user stare at an event listening entity for 1.5 seconds -->
</a-camera>
```

Then have a event listening entity with `click` or `fusing` event listener.
```
AFRAME.registerComponent('change-color-on-hover',{
    schema: {
        color: {default: '#FFF'},
        size: {type: 'int', default: 1}
    }

    init: function() {
        var data = this.data; // Get the data in the component, if any
        var el = this.el; // element tag
        var defaultColor = el.getAttribute('material').color; // Get the current entity's color

        el.addEventListener('fusing', function() {
            if (data.color) {
                el.setAttribute('color', data.color) // Change entity to the color written in the component, if available
            }
        })

        el.addEventListener('mouseleave', function() {
            el.setAttribute('color', defaultColor) // Change entity back to default color
        })
    }

})
```
> [!NOTE]
> After `fuseTimeout` countdown ended, a `click` event will be fired. Therefore a delayed event can be triggerred when `click` event is used instead of `fusing` event.

