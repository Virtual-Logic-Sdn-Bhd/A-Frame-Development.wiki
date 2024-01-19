# Asset
A-Frame allow the use of assets, which allow us to **add a predefined entity's identity to allow repeating uses**.

# Asset Management System
A-Frame consists of an assets management system, where we can define our assets for preloading and caching for improved performance.

To define an asset management system, use `<a-assets>` tag within the `<a-scene>` tag.
```
<a-scene>
  <a-assets>
  </a-assets>
</a-scene>
```
Any asset placed within the `<a-assets>` tag will be preloaded.

> [!IMPORTANT]
> The A-Frame scene will not be rendered or initialized until the browser fetches all the assets, or the asset system timeout. <br/><br/>
> Therefore, if you encounter error such as [3D Model not loaded](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Issue-%E2%80%90-Model-Not-Loaded) or [unable to load](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Issue-%E2%80%90-Unable-to-Load-or-Stuck-at-Loading), consider checking the assets management system if you have one.

## Defining Asset
Asset in A-Frame can be in any forms, these include:
| Asset Type | Description |
| --- | --- |
| `a-asset-item` | 3D models and materials |
| `audio` | Audio files|
| `img` | Image files / textures |
| `video` | Video files / textures |

For example:
```
<a-scene>
  <!-- Defining Asset Management System -->
  <a-assets>
    <a-asset-item id="my-model" src="my-model.gltf"></a-asset-item>
    <audio id="my-audio" src="my-model.mp3"></audio>
    <img id="my-img" src="my-img.png">
    <video id="my-video" src="my-video.mp4"></video>
  </a-assets>

  <!-- Implement assets -->
  <a-box material="src: #my-img"></a-box>
  <a-box material="src: #my-video"></a-box>
  <a-sound src="#my-audio"></a-sound>
  <a-entity gltf-model="#my-model"></a-entity>
</a-scene>
```

## Asset Management System's Event

### Setting Timeout
`timeout` component is a component in the `a-assets` that will define when the scene will start render regarding of whether all assets have loaded.

| Component | Description |
|-|-|
| `timeout` | delay before the scene start rendering in milliseconds(ms) |

For example,
```
<a-assets timeout="10000">
  <!-- After 10 seconds, the scene will be rendered regarding of whether the assets are all loaded -->
</assets>
```

### Events for Each Asset
|| Event Name | Description |
| --- | --- | --- |
| `a-assets` | `loaded` <br/> `timeout` | All assets were loaded or timed out. <br/> Assets timed out. |
| `a-asset-item` | `error` <br/> `progress` <br/> `loaded` | Fetching error. <br/> Fetching in progress. <br/> Asset was loaded. |
| `img` | `load` | Image was loaded. |
| `audio` and `video` | `error` <br/> `progress` <br/> `loadeddata` | Fetching error. <br/> Fetching in progress. <br/> Asset was loaded. |

To understand how asset management system, refer [here](https://aframe.io/docs/1.5.0/core/asset-management-system.html#how-it-works-internally) for details.

# Mixins
Mixins is a way to define a commonly-used component properties.

Mixins works like `class` in Object-Oriented Programming, which we can define a property and repeatly use it for different entity.

To define a mixin, define a `a-mixin` in the asset management system.
```
<a-assets>
  <a-mixin id="red" material="color: red" ></a-mixin>
  <a-mixin id="cube" geometry="primitive: box"></a-mixin>
</a-assets>
```
Then define the `#id` in the `mixin` component in the entities.
```
<a-entity mixin="red cube" ></a-entity>
<a-box mixin="red" ></a-box>
```

> [!NOTE]
> If the mixins properties collide with each other, the last mixin will be taken, or if there are inline property, the inline property will be taken.
> ```
> <a-scene>
>   <a-assets>
>     <a-mixin id="red" material="color: red"></a-mixin>
>     <a-mixin id="blue" material="color: blue"></a-mixin>
>   </a-assets>
>
>   <a-box mixin="red blue"></a-box>
>   <!-- The box will be blue color -->
>
>   <a-box mixin="red blue" material="color: green"></a-box>
>   <!-- The box will be green color -->
> </a-scene>
> ```

