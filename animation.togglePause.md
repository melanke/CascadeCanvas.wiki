### void togglePause()
If the animation is paused it resumes it, if the animation is playing it pauses it

```javascript
var x = 0;

var animation = new CC.Animation(function(){
    x++;
    console.log(x);
});

CC.startLoop();
animation.start();

setInterval(function(){
    animation.togglePause();
}, 1000);
```
[Try this code](http://jsfiddle.net/2yjba45j/)