## Mindset

The Web and particularly WebGL are still tested as a sustainable platform for 3D applications. Mainly this is more of a tooling problem (and experience in using it) rather than a hard limit in existing potential. 

On the other hand, web development has a tradition that is unique and rather different from native development, where 3D used to live till now. Thus there's a need for 3D to be _reformed_ in a way that it meets existing web development standards, rather than going the other route and porting existing native 3D frameworks on the Web. 

Created out of this need is Construct.js, an HTML5 framework that leverages existing open source libraries to render 3D graphics, using preconceived conventions while taking a firm stance towards following best practices. 

## Concept

Construct.js is a framework focused around WebGL apps that uses popular open source libraries as dependencies. It's aim is to enhance rapid development, while being a lightweight wrapper that preserves all the set conventions of the dependency libraries.

Summary

An introductory tutorial on a lightweight WebGL framework that uses existing open source libraries for fast-paced and agile development. 

[Separation of concerns](http://en.wikipedia.org/wiki/Separation_of_concerns) in programming 


Instrumental components of Construct.js are: 
* [jQuery Three](https://github.com/makesites/jquery-three), a jQuery plugin that connects Three.js with markup tags
* [Backbone APP](https://github.com/makesites/backbone-app) - an extension library for Backbone.js that includes a number of common conventions under the ```app``` namespace. 
* [Handlebars.js](http://handlebarsjs.com/), a simple javascript template engine

Construct.js can be used to generate any sort of 3D on the browser but is predominantly curated for interactive 3D, mostly applied in video games. 

Before we move on, maybe addressing some on the obvious criticisms is appropriate. 

## What’s the point? 

There are many game development frameworks out there that run natively on devices using compiled code. They are optimized and can deploy across platforms. I have had the pleasure to use most of them throughout the years and they do have their strong points. Creating a codebase with one of those frameworks is reasonable, as long as there’s the understanding 
that the application you create will only work using the selected framework, which in most cases is proprietary technology that requires licensing. 
 
The Web has its own benefits - predominantly because of its distributed, network-based nature. Modern browsers come with a set of Web APIs that allow access to complex functions like geolocation with practically no custom code. In addition there’s a vibrant developer community that outputs open source libraries that range across all areas of application development. Building an app using HTML5 standards and relying on open source is a sure way to leverage pre-existing tech and bring down production costs - including development, maintenance and licensing. 


In comparison to other HTML5 frameworks, most of them have similar features, namespace definitions and use the “all under one roof” approach. Construct.js is in fact trying to avoid this practice by depending on popular libraries like Backbone.js, Underscore, Handlebars.js, Three,js, jQuery and Require.js. It’s non-intrusive and all conventions can be overridden.

Technically Construct.js can be perceived as a binding shell rather than a development framework. More interestingly, Construct.js is not relying solely on JavaScript. Markup has proven its utility in the DOM and separation of concerns is one of the fundamental principles it’s trying to enforce by using a combination of markup tags, CSS styles and JavaScript. The core belief is that 3D needs to be constructed on the web like all other DOM elements, following the same concepts & conventions.

The approach to setting these conventions is noteworthy, as Construct.js is built with the foresight to upcoming evolutions of the web platform like EcmaScript 6 and web components using the [Shadow DOM](http://www.html5rocks.com/en/tutorials/webcomponents/shadowdom/), and tries to “play nice” with existing web APIs and set standards. Construct.js was created to free web developers, not get them tied to another framework they can’t escape. It won’t try to take over the full development stack or the whole browser viewport. It’ll just be contained to where it’s defined and run the code that’s needed.


