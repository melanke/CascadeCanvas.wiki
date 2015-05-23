### void beforeStart( Function callback )
Register a function to be called when the animation is about to start

```javascript

var x;

var animation = new CC.Animation(function(){
    x++;
    console.log(x);
}, 80);

animation.beforeStart(function(){
   x = 0; //every time the animation starts again this function will be called
//x will be from 0 to 80 repeatedly, without it, the animation will start from 0 to infinity
});

CC.startLoop();
animation.loop();

```
[Try this code](http://jsfiddle.net/42zxposs/)