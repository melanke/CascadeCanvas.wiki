### void CC.draw( )
Draws everything, called at each gameloop, only useful if the gameloop is stopped.
```javascript
CC.loadScreens(); 
//startLoop calls loadScreens automatically, since we will not startLoop we have to call loadScreens manually

var el = CC.new("#El", {
    x: 10,
    y: 10,
    w: 40,
    h: 40
});

el.layers.base = { fill: { color: "gold" } };

CC.draw();

//it will not draw red because we only called 'draw' before that
el.layers.base = { fill: { color: "red" } };
```
[Try this code] (http://jsfiddle.net/5s8xho03/)