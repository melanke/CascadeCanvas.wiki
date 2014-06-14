The game/application runs in a loop and allows it to run smoothly regardless of a user's input or lack thereof. Every iteration of the loop triggers the "enterframe" event, and a lot of CC components use this to update itself, for instance the [[Drawer]] will draw the game at each iteration of the loop.

### Event "enterframe"
An event that is triggered at each loop iteration.
```javascript
var i = 0;

CC.bind("enterframe", function(){
    i++;
    console.log("enterframe: " + i);
});

CC.startLoop();
```
[Try this code](http://jsfiddle.net/7RSp8/)

### [[CC.startLoop( )]]
Starts the loop routine. Used to start the game/application after the initialization or resume when it is stopped.

### [[CC.stopLoop( )]]
Stops the loop routine. Used to end or pause the game/application.

### [[CC.isRunning( )]]
Check if the loop is already started and has not been stopped.