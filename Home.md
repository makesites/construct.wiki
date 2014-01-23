![equation](http://constructjs.org/assets/img/construct_equation.png)

A lightweight WebGL framework that uses existing open source libraries for fast-paced and agile development. The Web and particularly WebGL are still tested as a sustainable platform for video games. Mainly this is more of a tooling problem (and experience in using it) rather than a hard limit in existing potential. Created out of this need is an HTML5 framework that leverages existing open source libraries to render 3D graphics, using preconceived conventions while taking a firm stance towards following best practices. That’s Construct.js

[Separation of concerns](http://en.wikipedia.org/wiki/Separation_of_concerns) in programming 

### Continue reading

* [Architecture](./wiki/architecture)
* [API](./wiki/api)
* [Options](./wiki/options)
* [Objects](./wiki/objects)
* [Extensions](./wiki/extensions)
* [References](./wiki/references)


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


```
	function init( app ){

	}
	construct( init );
```

What can you do with it?

# Examples


[![Side-scroller](http://constructjs.org/assets/img/thumb_placeholder.jpg)](https://github.com/amigame/scroller)
[![FPS shooter](http://constructjs.org/assets/img/thumb_placeholder.jpg)](https://github.com/amigame/browsertag)
[![Multiplayer](http://constructjs.org/assets/img/thumb_placeholder.jpg)](https://github.com/amigame/speedmania)
[![Screensaver](http://constructjs.org/assets/img/thumb_placeholder.jpg)](https://github.com/amigame/invadersunited)



Using markup:
```

```
## Features 

Construct.js is build with a modular architecture - thus all the elements are optional. You can choose to use whatever you want based on your application's specific needs.

### Seamless multiplayer 

In the context of a web browser, being online is almost a given. Construct.js merges the single player & multi player as part of the same experience. 

It's like stepping in a chatroom in the middle of a discussion...

## Download 

...
