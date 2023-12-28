Welcome to the A-Frame-Development wiki!
This wiki is a step-by-step A-Frame development process in a website

# A-Frame Installation

There are several ways to start an A-Frame development
1. Develop Locally using plain HTML file without installing any folder.
2. Develop from template in [Glitch](https://glitch.com/~aframe).

## Develop Locally

Create an `.html` file and include A-Frame JS Build in the `<head>` tag:
```
<html>
    <head>
        <script src="https://aframe.io/releases/1.5.0/aframe.min.js"><script>
    </head>
</html>
```
<br/>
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

## Develop Online

Go to [Glitch](https://glitch.com/~aframe) and start remix the given code by clicking the
**Remix your own** button
![Glitch Remix Your Own Button](https://github.com/Virtual-Logic-Sdn-Bhd/A-Frame-Development/blob/aa7b001b88866cd182ba4c8175f8ca8a073ba81d/assets/Capture.JPG)

- [ ] Add more
