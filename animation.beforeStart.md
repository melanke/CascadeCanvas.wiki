### void beforeStart( Function callback )
Register a function to be called when the animation is about to start

```javascript

var x;

var animation = new CC.Animation(function(){
    x++;
    console.log(x);
}, 80);

animation.beforeStart(function(){
   x = 0; 
});

CC.startLoop();
animation.loop();

```
[Try this code](http://jsfiddle.net/42zxposs/)