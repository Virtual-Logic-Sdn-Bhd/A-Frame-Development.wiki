# Issue Overview
The browser have **low performance** issue where the framerate would drop significantly or the webpage will require a set amount of time to adapt the A-Frame.

# Hardware Limitation
When running A-Frame on a webpage, the browser will take up some resources and causes low performance issue, where the browser's framerate would drop significantly or it will take a set amount of time to adapt the A-Frame.

Therefore, to run A-Frame smoothly on a webpage, we need a certain hardware specification. Luckily A-Frame official developers have mention this in their documentation.

## Platform Specifications
A-Frame supports variety of platform including:
- VR on desktop / mobile with a headset
- VR on standalone headset
- AR on headsets and mobile

## Hardware Specifications
Recommended hardware to run A-Frame smoothly:
- HTC Vive
- Oculus Rift
- Oculus Quest, Quest 2 and Quest 3
- Oculus Go
- Valve Index
- Vive Focus

For general hardware recommendations, any hardware that fulfil these hardware specifications will most likely run A-Frame smoothly:
- Oculus Rift Hardware Recommendations
- HTC Vive Hardware Recommendations
- iOS devices: iPhone 6 or above
- Android devices: Galaxy S6 or above

## Browser Specifications

A-Frame supports any browser that implements the [WebXR specification](https://immersive-web.github.io/webxr/), and flat 3D for most browsers. These include:
- Supermedium (Oculus / Steam)
- Firefox
- Oculus Browser
- Microsoft Edge
- Chrome
- Samsumg Internet
- Exokit

For mobile browsers, most of the modern browsers that don't have WebXR uses [WebVR polyfill](https://github.com/googlevr/webvr-polyfill) will be able to run A-Frame but might have low quality experience. These include:
- iOS devices
    - Safari
    - Firefox
- Android
    - Chrome
- Samsung Internet
- UC Browser

For flat / plain 3D only, A-Frame supports all modern browsers, specifically browsers that support WebGL. These include:
- Firefox
- Chrome
- Safari
- Edge
- Internet Explorer 11

> [!NOTE]
> These are only recommended specifications, it may vary through time and different devices.

# Other possible causes
If hardware was not the issue, the lack in performance might be due to **excess JavaScript loading or calculation**, which increase the work load of the browser. Try reduce the JavaScript code's runtime or load the JavaScript in an efficient way.

It could also be caused by **browser settings or browser version**. Try re-configure the browser setting or update browser version.