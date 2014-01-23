![equation](http://constructjs.org/assets/img/construct_equation.png)

A lightweight, non-intrusive framework for WebGL, built on top of popular open source libs. Construct.js aims to enforce rapid development, treat 3D as an extension of (regular) web development, and stay true to all set conventions of the dependency libraries. It can be used to generate any sort of 3D on the browser but is predominantly curated for interactive 3D, mostly found in video games. 


## Features 

* [Plays nice with popular libraries](wiki/architecture) - Handlebars, jQuery, Backbone are integral parts of the framework.
* [Modular architecture](wiki/extensions) - all the elements are optional. You can choose to use whatever you want based on your application's specific needs.
* [Extending web development](wiki/objects) - don't try to shoehorn yourself into a _traditional_ mindset that might not be the most suitable for 3D on the browser. Instead, create 3D as a natural extension of web development.


### Continue reading

* [Architecture](wiki/architecture)
* [API](wiki/api)
* [Options](wiki/options)
* [Objects](wiki/objects)
* [Extensions](wiki/extensions)
* [References](wiki/references)


## Examples

[![Side-scroller](http://constructjs.org/assets/img/thumb_placeholder.jpg)](https://github.com/amigame/scroller)
[![FPS shooter](http://constructjs.org/assets/img/thumb_placeholder.jpg)](https://github.com/amigame/browsertag)
[![Multiplayer](http://constructjs.org/assets/img/thumb_placeholder.jpg)](https://github.com/amigame/speedmania)
[![Screensaver](http://constructjs.org/assets/img/thumb_placeholder.jpg)](https://github.com/amigame/invadersunited)

Checkout more in the [Showcase](wiki/showcase).


## One minute walkthrough

The main idea is to extend existing web development to cover 3D, rather than creating a whole different mindset all together. So, as we're used to in traditional web development, we mostly work with HTML for structure, CSS for styling and JavaScript for the binding logic. 

If for example we want to create a 3D environment, we would define it with markup as such:
```
<scene>
	<camera class="perspective" data-fov="30" data-far="4000"></camera>
	<player></player>
	<terrain></terrain>
</scene>
```

The styling properties of the elements will be defined with css, like this:

```
.player {
        transform: translate3d( -40px, 0, 0) rotate3d(0, 0, 1, -90deg);
        color: #00f;
}
```

Finally we will initiate Construct.js by including the library in our web page. The main library acts as a dependency loader for all the other scripts that are required. 

```
construct.configure(function(){

	//function 
	construct.register( construct.input(["mouse"]) );
	
});
construct( options, callback );
```
example code..

```
	function init( app ){

	}
	construct( init );
```

What can you do with it?



Using markup:
```

```

## Tutorials 

Here's a few articles that will walk you through creating some working examples: 

* [Creating a side scroller](wiki/Tutorial:-Creating-a-side-scroller)


## Download 

To start using Constrcut.js download the latest source from the [github repo](http://github.com/makesites/construct).

Or to jumpstart your development you can fork one of the open source projects at [Amigame](http://github.com/amigame). 

