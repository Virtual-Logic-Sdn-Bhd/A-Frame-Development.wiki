# A-Frame Installation

There are several ways to start an A-Frame development:
1. Develop Locally using plain HTML file without installing any folder.
2. Develop from modifying template in [Glitch.com](https://glitch.com/~aframe).

## Develop Locally
Create an `.html` file and include A-Frame JS Build in the `<head>` tag:
```
<html>
    <head>
        <script src="https://aframe.io/releases/1.5.0/aframe.min.js"></script>
    </head>
</html>
```

## Develop Online
Glitch is an online editor for building web and a great place to start developing A-Frame (if you're not a fan of documentation).

To start building an A-Frame, go to [Glitch.com](https://glitch.com/~aframe) and start remix the given code by clicking the
**Remix your own** button.
|<img width="600" src="https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/blob/c7c1b76b3d24807d51ef09ae278aca36819d1b33/assets/img/Home-Glitch.JPG">|
| :---: |
|*Glitch Remix Your Own Button*|

## Other Installation
Other than the main A-Frame JS Build, there are also other JS Build that extend the usability of A-Frame. E.g.

- [control-movement JS](https://github.com/c-frame/aframe-extras/blob/master/src/controls)
    - Extension for configuring movement control
    - Addition of mobile devices control, HMD controller control, etc.
- [aframe-environment-component JS](https://github.com/supermedium/aframe-environment-component)
    - Extension for configuring environment
    - Allow A-Frame scene to have more basic environment settings 
- [aframe-physics-system JS](https://github.com/n5ro/aframe-physics-system)
    - Extension for configuring physics properties 
    - Allow A-Frame entity to affect by collisions, forces, gravity, etc.

> [!NOTE]
> These extension may vary in A-Frame version, either the extension are:
> - Included in the most recent release of A-Frame JS Build and causing script clashing
> - or, the extension is not compatible with A-Frame JS Build you are using.
> 
> therefore make sure the extension JS Build supports the version of A-Frame JS Build that you are using.
