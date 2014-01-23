Once construct.js is loaded, it takes up the global namespace ```construct``` and all operations can be done through methods in that namespace. 

Main setup actions are the following: 

## .register( [function] )

This is how you initiate extensions, that act as middleware. 

## .configure( [function] )

This is how you inject logic that gets executed when all dependencies are loaded, aka on initialization. 

## .lang( [object] )

This is how you can extend language support in your app - language strings are saved in ```window.locale```

