Here's a simple tutorial for exporting a Blender scene into Nori.

## Creating the scene

First, we need to create a scene in Blender in order to export it to the Nori format. Make sure you take into account the restrictions for features that can be exported into Nori! For the purpose of this first tutorial, you can use the example scene included in this repo.

<div align="center">
  <img width="700" src="https://github.com/ZenithGD/BlenderNoriPlugin/assets/37598162/5bdd7fa9-b04a-4c0c-ab54-2934e8d56f49">
  <p>Example scene in Blender.</p>
</div>

## Exporting the scene into the Nori format

Now, it's as easy as clicking the "Export Nori scenes..." option, under File > Export...
<div align="center">
  <img width="700" src="https://github.com/ZenithGD/BlenderNoriPlugin/assets/37598162/efff18b6-e943-4c50-a75c-fc60689a69a3">
  <p>Export Nori scene.</p>
</div>

A file dialog will show, where you can select where to store your Nori description. Furthermore, you can customize which features are going to be exported into the scene, as well as some scene parameters, like the number of samples per pixel, etc...

<div align="center">
  <img width="500" src="https://github.com/ZenithGD/BlenderNoriPlugin/assets/37598162/0094f61d-ac86-444e-891f-e091aca9d823">
  <p>File dialog and export options.</p>
</div>

Once you're happy with the setup, click over "Export Nori Scene". This will create the following folder structure:

<div align="center">
  <img width="100" src="https://github.com/ZenithGD/BlenderNoriPlugin/assets/37598162/0f68f3f4-251f-4f4a-82d3-cc01365cbb2b">
  <p>Exported scene's folder structure.</p>
</div>

## Rendering with Nori
If everything is okay, the plugin should have exported a XML scene similar to the following snippet:
```xml
<?xml version="1.0" ?>
<scene>
	<integrator type="path_mis"/>
	<sampler type="independent">
		<integer name="sampleCount" value="128"/>
	</sampler>
	<camera type="perspective">
		<float name="fov" value="39.597755335771296"/>
		<float name="nearClip" value="0.10000000149011612"/>
		<float name="farClip" value="100.0"/>
		<integer name="width" value="800"/>
		<integer name="height" value="500"/>
		<transform name="toWorld">
			<scale value="1.000000 1.000000 -1.000000"/>
			<matrix value="1.0,0.0,0.0,0.0,0.0,0.3316195011138916,-0.9434131979942322,-4.702550888061523,0.0,0.9434131979942322,0.3316195011138916,1.9520505666732788,0.0,0.0,0.0,1.0"/>
		</transform>
	</camera>
        <!-- many more mesh descriptions... -->
	<mesh type="obj">
		<string name="filename" value="meshes/Sphere.obj"/>
		<bsdf type="roughsubstrate" name="Material.008">
			<color name="kd" value="0.000000,0.150287,0.800482"/>
			<float name="alpha" value="0.500000"/>
		</bsdf>
	</mesh>
</scene>
```

Now, assuming you execute Nori with the command `./build/nori`, you just have to pass the exported XML scene description as argument!

```
./build/nori <scene_path>/example.xml
``` 
<div align="center">
  <img width="200" src="https://github.com/ZenithGD/BlenderNoriPlugin/assets/37598162/0d4722da-d91b-40d7-8fbe-3f66c9af560e">
  <p>Blender result.</p>
</div>
<div align="center">
  <img width="200" src="https://github.com/ZenithGD/BlenderNoriPlugin/assets/37598162/b08b1b2b-9779-4480-ba21-511381b17ef4">
  <p>Render done with Nori.</p>
</div>

As you can see, the results are pretty similar!

