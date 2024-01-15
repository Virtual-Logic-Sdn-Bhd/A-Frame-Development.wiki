# Base Element

To create a base environment for A-Frame, use `<a-scene>` tag inside the `<body>` tag.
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
my_aframe.html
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
```
another_page.html
<html>
    <body>
       <iframe id="aframe" src="my_aframe.html" title="a-test"></iframe>
    </body>
</html>
```
This way the development of A-Frame can be done separately from the main page that contain other content.

# Entity

Any object inside the `<a-scene>` tag are considered as A-Frame entity or known as `<a-entity>`. Every entity is **an object that can have component that allow the object to behave accordingly**. E.g.
```
<a-scene>
    <a-entity camera position="0 1.6 0"></a-entity>
</a-scene>
```
This `<a-entity>` would act as a camera and have default vector 3D position of (0, 1.6, 0).

Other than the basic `<a-entity>`, there are also various primitives tag, these tag are **predefined tag** that act according to its name. E.g. instead of using `camera` component, we could use `<a-camera>` instead 
```
<a-camera position="0 1.6 0"><a-camera>
```
This would work essentially the same as the A-Frame entity above.

The primitives will be introduced in other development chapters.

The full list of primitives can be viewed in [the official documentation](https://github.com/aframevr/aframe/tree/master/docs/primitives)