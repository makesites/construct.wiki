Functionality is encapsulated in independent components, which communicate with the main lib using the ```construct`` object loaded in the global namespace. 

The officially supported list of components are available at: 
http://github.com/construct-components

Developers are encouraged to extend the core library with their own components, that could be either app specific or re-usable in nature. 
 
The template for any given component is at: 
http://github.com/construct-components/component

Collections are compiled for types of components, to shorten the dependency list on the application level. 

## 
construct-asset
construct-terrain

object-lod


<link type=“import” href=“components/construct-elements”>

construct-water
construct-fog
construct-rain


<link type=“import” href=“components/construct-nature”>

construct-tree
construct-bush
construct-grass
<grass is="construct-grass">
app.ui.slider
construct.grass

<link type=“import” href=“components/construct-city”>

construct-building
construct-road


construct-vehicles


<link type=“import” href=“components/constuct-characters”>


construct-human
construct-animal

=======================


construct-objects

construct-physics



## Sample application


```html
<x-construct>
	<scene is=“construct-scene”>
		<water is=“construct-water”>
	</scene>
</x-construct>
```
