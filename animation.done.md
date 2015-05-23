### void done()
Completes the animation

```javascript
var x = 0;

var animation = new CC.Animation(function(){
    x++;
    console.log(x);
});

animation.then(function() {
    alert("The animation is completed at:"+x);
});

CC.startLoop();
animation.start();

setTimeout(function(){
    animation.done();
}, 2000);
```
[Try this code](http://jsfiddle.net/tr0ez6gx/)

### If the animation is in loop it won't stop after 'done'
You will need to pause it

```javascript
var x = 0;

var animation = new CC.Animation(function(){
    x++;
    console.log(x);
});

animation.then(function() {
    console.log("The animation is completed at:"+x);
});

CC.startLoop();
animation.loop();

setTimeout(function(){
    animation.done();
}, 2000);

setTimeout(function(){
    animation.done();
    animation.pause();
}, 3000);
```
[Try this code](http://jsfiddle.net/4svpmxcg/)