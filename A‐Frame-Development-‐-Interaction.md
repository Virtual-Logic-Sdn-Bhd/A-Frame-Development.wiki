# Interaction Setup

Interaction in A-Frame allow users to interact with A-Frame entity, there are 2 component required to allow interaction:
- Event Listener Entity
- Event Starter Entity

## Event Listening Entity

Event Listening Entity are entity that has an Event Listener to trigger a specific event.

There are several ways to make an Event Listener in an A-Frame entity:
1. Using JavaScript / jQuery event listener 
2. Using Event Set Component of A-Frame
3. Using A-Frame `registerComponent` in JavaScript

> [!NOTE]
> Using **JavaScript / jQuery** and **Event Set Component** can only handle simple interactions, 
> if a more complex interactions is required use **[`registerComponent`](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/_new#a-frame-registercomponent)**


### JavaScript / jQuery Event Listener

Using the default `addEventListener` to an A-Frame entity.

Suppose the A-Frame contain a `a-box` entity:
```
<a-box id="my-box" position="0 0 0" color="red"></a-box>
```

To add an event listener to the `a-box`:<br/>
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

### Event Set Component

[Event Set Component](https://github.com/supermedium/superframe/tree/master/components/event-set) is an A-Frame component used to register an event listener to an object that allow changing its properties.

To use the event set component, first we need to include the corresponding JS Build (for A-Frame version 1.5.0):
```
<script src="https://unpkg.com/aframe-event-set-component@3.0.3/dist/aframe-event-set-component.min.js"></script>
```

Then, specify the event set in the A-Frame entity that require an event listener using `event-set__{EVENT_NAME}` . The `EVENT_NAME` can be a predefined name or a custom name.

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
| Attribute Name | Attribute Property |
| --- | --- |
| `_event` | The name for the event |
| `_target` | The target(s) for the event |
| `_delay` | The time delay to start the event in milliseconds(ms) |



### A-Frame `registerComponent`

`registerComponent` is used to register a custom component in A-Frame.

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
There are also multiple methods that control the lifecycle of the component, some of them works similarly to Unity `Start` and `Update` methods. Refer [here](https://aframe.io/docs/1.5.0/core/component.html#definition-lifecycle-handler-methods) for the overview of the methods

For example, to create a component that will change color when hovered:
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
Therefore, when the `a-box` is hovered, its colour will change from blue to red and vice versa.

For more details on writing a component refer to [Register a Component](https://aframe.io/docs/1.5.0/core/component.html#register-a-component) and [Writing a Component](https://aframe.io/docs/1.5.0/introduction/writing-a-component.html) documentation.

## Event Starter Entity

Event Starter Entity is the entity that start an event by interacting with event listener entity. These include:
- pointing devices on desktop
- HMD Controller
- Touch Screen on mobile devices
The configuration for the event starter entity for each devices are different.

