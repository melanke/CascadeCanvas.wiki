### void start()
Starts the animation from the beginning

```javascript
var x;

var animation = new CC.Animation(function(){
    x++;
    console.log(x);
}, 10000);

animation.beforeStart(function(){
   x = 0; 
});

CC.startLoop();

setInterval(function(){
    //every second we restart the animation
    animation.start();
}, 1000);
```
[Try this code](http://jsfiddle.net/36Lxkx7e/)