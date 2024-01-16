Welcome to the A-Frame-Development wiki!<br/>
This wiki is a step-by-step A-Frame development process in a website

# Table of Content
- [Table of Content](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki)

- [Before Reading Clarification](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/Before-Reading-Clarification)

- [A-Frame Development - Installation](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Installation)
  - [A-Frame Installation](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Installation#a-frame-installation)
    - [Develop Locally](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Installation#develop-locally)
    - [Develop Online](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Installation#develop-online)
  - [Other Installation](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Installation#other-installation)

- [A-Frame Development - Setup](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Setup)
  - [Base Element](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Setup#base-element)
  - [Entity](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Setup#entity)

- [A-Frame Development - Camera](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Camera)
  - [Look Controls](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Camera#look-controls)
  - [WASD Controls](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Camera#wasd-controls)
  - [Custom Camera](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Camera#custom-camera)

- [A-Frame Development - Movement Control](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Control-Movement)
  - [Keyboard, Touch, Gamepad and Trackpad Control](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Control-Movement#keyboard-touch-gamepad-and-trackpad-control)
  - [Checkpoint and Nipple Control](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Control-Movement#checkpoint-and-nipple-control)

- [A-Frame Development - Interaction](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Interaction)
  - [Event Listening Entity](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Interaction#event-listening-entity)
    - [JavaScript / jQuery Event Listener Method](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Interaction/_edit#javascript--jquery-event-listener-method)
    - [Event Set Component](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Interaction#event-set-component)
    - [A-Frame registerComponent Method](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Interaction#a-frame-registercomponent-method)
  - [Event Starting Entity](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Interaction#event-starting-entity)
    - [Desktop](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Interaction#desktop)
      - [Cursor Entity](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Interaction#cursor-entity)
      - [RayOrigin as Cursor](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Interaction#rayorigin-as-cursor)
    - [Head Mounted Devices](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Interaction#head-mounted-devices)
      - [Cursor Entity](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Interaction#cursor-entity-1)
      - [laser-controls Component](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Interaction#laser-controls-component)
    - [Mobile Devices](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Interaction#mobile-devices)
      - [Gaze-Based Interaction](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Interaction#gaze-based-interaction)

- [A-Frame Development - Environment](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Environment#environment)
  - [Environment Setup](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Environment#environment-setup)
    - [`a-sky` primitive](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Environment#a-sky-primitive)
    - [3D Model](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Environment#3d-model)
    - [A-Frame Environment Component](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Environment#a-frame-environment-component)
  - [Lighting](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Environment#lighting)
    - [Properties of light Componenet](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Environment#properties-of-light-componenet)
    - [Type of Light](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Environment#type-of-light)
    - [Casting Shadow](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Environment#casting-shadow)

- [A-Frame Development - 3D Model](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-3D-Model)
  - [Importing 3D Model](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-3D-Model#importing-3d-model)
    - [`glTF 2.0. file`](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-3D-Model#gltf-20-file)
      - [Events](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-3D-Model#events)
    - [`.obj file` and `.mtl file`](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-3D-Model#obj-file-and-mtl-file)
    - [Other File Format](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-3D-Model#other-file-format)
  - [Important Note](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-3D-Model#important-note)

- [A-Frame Development - Material](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Material)
  - [Material Component](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Material#material-component)
    - [Built-in Materials](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Material#built-in-materials)
    - [Texture](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Material#texture)
    - [Custom Shader](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Material#custom-shader)
    - [Using `registerShader` handler](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Material#using-registershader-handler)
    - [Using GLSL](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Material#using-glsl)

- [A-Frame Developement - Asset and Mixins](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Asset-and-Mixins)
  - [Asset](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Asset-and-Mixins#asset)
  - [Asset Management System](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Asset-and-Mixins#asset-management-system)
    - [Defining Asset](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Asset-and-Mixins#defining-asset)
    - [Asset Management System's Event](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Asset-and-Mixins#asset-management-systems-event)
      - [Setting Timeout](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Asset-and-Mixins#setting-timeout)
      - [Events for Each Asset](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Asset-and-Mixins#events-for-each-asset)
  - [Mixins](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Asset-and-Mixins#mixins)


- [A-Frame Development - Physics](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Physics)
  - [A-Frame Physics System](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Physics#a-frame-physics-system)
  - [Using Navigation Mesh](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Physics#using-navigation-mesh)
    - [Player Entity](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Physics#player-entity)
    - [Navmesh](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Development-%E2%80%90-Physics#navmesh)

- [A-Frame Issue - Low Performance](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Issue-%E2%80%90-Low-Performance)
- [A-Frame Issue - Model Not Loaded](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Issue-%E2%80%90-Model-Not-Loaded)
- [A-Frame Issue - Unable to Load or Stuck at Loading](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-Issue-%E2%80%90-Unable-to-Load-or-Stuck-at-Loading)

- [A-Frame Specification](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/wiki/A%E2%80%90Frame-%E2%80%90-Specification)