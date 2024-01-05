
# Issue Overview
3D Model does not show up in the A-Frame and there is no error showing up in the browser inspector.

# Missing Directories
Missing directory 3D Model could cause the model to return a 404 error, but A-Frame can still run normally without the model. 

Missing directory can be caused by:
- Mistyped source
- Incompatible file format / file name
- Misplaced file source

Try checking the directories and make sure the files are in the correct path.

# Model Format
A-Frame supports different format of files, as long as the file has a three.js loader. However, as of A-Frame 1.5.0, **gltf / glb 2.0** and **obj and mtl** files are supported by the JS Build.

The file format that was recommended the most is **gltf / glb 2.0**, as it gains adoption as the standard for transmitting 3D models over the Web.

If there is no gltf or gltf 3D model available, try convert it using a converter or exporter, but the quality and originality of the model is not guarenteed.



