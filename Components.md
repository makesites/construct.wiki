
elem-water 
construct.elem.water 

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
