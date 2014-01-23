![equation](http://constructjs.org/assets/img/construct_equation.png)

a lightweight, non-intrusive framework for WebGL using popular open source libs as dependencies 

A lightweight WebGL framework that uses existing open source libraries for fast-paced and agile development. 
Construct.js is a framework focused around WebGL apps that uses popular open source libraries as dependencies. It's aim is to enhance rapid development, while being a lightweight wrapper that preserves all the set conventions of the dependency libraries.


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


# Examples

[![Side-scroller](http://constructjs.org/assets/img/thumb_placeholder.jpg)](https://github.com/amigame/scroller)
[![FPS shooter](http://constructjs.org/assets/img/thumb_placeholder.jpg)](https://github.com/amigame/browsertag)
[![Multiplayer](http://constructjs.org/assets/img/thumb_placeholder.jpg)](https://github.com/amigame/speedmania)
[![Screensaver](http://constructjs.org/assets/img/thumb_placeholder.jpg)](https://github.com/amigame/invadersunited)


## One minute walkthrough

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

Here's a few articles to walk you through creating some working examples: 

* [Creating a side scroller](./wiki/Tutorial:-Creating-a-side-scroller)


<p>Instrumental components of Construct.js are:</p>

<ul>
	<li>jQuery Three, a jQuery plugin that connects Three.js with markup tags</li>
	<li>Backbone APP - an extension library for Backbone.js that includes a number of common conventions under the “app” namespace.</li>
	<li>Handlebars.js, a simple javascript template engine</li>
</ul>

<p>Construct.js can be used to generate any sort of 3D on the browser but is predominantly curated for interactive 3D, mostly found in video games. Before we start using it, maybe addressing some on the obvious criticisms is appropriate.</p>

<h3>What’s the point?</h3>

<p>There are many game development frameworks out there that run natively on devices using compiled code. They are optimized and can deploy across platforms. I have had the pleasure to use most of them throughout the years and they do have their strong points. Creating a codebase with one of those frameworks is reasonable, as long as there’s the understanding that the application you create will only work using the selected framework, which in most cases is proprietary technology that requires licensing.</p>

<p>The Web has its own benefits - predominantly because of its distributed, network-based nature. Modern browsers come with a set of Web APIs that allow access to complex functions like geolocation with practically no custom code. In addition there’s a vibrant developer community that outputs open source libraries that range across all areas of application development. Building an app using HTML5 standards and relying on open source is a sure way to leverage pre-existing tech and bring down production costs - including development, maintenance and licensing.</p>

<h3>Not another HTML5 framework!</h3>

<p>Every other day we see someone reinvent the wheel and release a new JavaScript framework. Most of them have similar features, namespace definitions and use the “all under one roof” approach. Construct.js is in fact trying to avoid this practice by depending on popular libraries like Backbone.js, Underscore, Handlebars.js, Three,js, jQuery and Require.js(5). It’s non-intrusive and all conventions can be overridden.</p>

<p>Technically Construct.js can be perceived as a binding shell rather than a development framework. More interestingly, Construct.js is not relying solely on JavaScript. Markup has proven its utility in the DOM(7) and separation of concerns(6)  is one of the fundamental principles it’s trying to enforce by using a combination of markup tags, CSS styles and JavaScript. The core belief is that 3D needs to be constructed on the web like all other DOM elements, following the same concepts & conventions.</p>

<p>The approach to setting these conventions is noteworthy, as Construct.js is built with the foresight to upcoming evolutions of the web platform like EcmaScript 6 and web components using the Shadow DOM(8), and tries to “play nice” with existing web APIs and set standards. Construct.js was created to free web developers, not get them tied to another framework they can’t escape. It won’t try to take over the full development stack or the whole browser viewport. It’ll just be contained to where it’s defined and run the code that’s needed.</p>

## Download 

...
