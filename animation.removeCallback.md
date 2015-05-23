### void removeCallback( Function callback )
Removes a callback registered with animation.then or animation.beforeStart

```javascript
var x = 0;

var animation = new CC.Animation(function(){
    x++;
    console.log(x);
}, 80);

var cb = function() {
    console.log("triggered only the first time it ends");
    animation.removeCallback(cb);
};

animation.then(cb);

CC.startLoop();
animation.loop();
```
[Try this code](http://jsfiddle.net/v7tkh8bj/)