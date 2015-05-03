### void then( Function callback )
Register callbacks, functions to be called when the animation completes

```javascript
var animation = new CC.Animation(function(){}, 80);

CC.startLoop();

animation.then(function() {
    alert("end of animation");
});

animation.start();
```
[Try this code](http://jsfiddle.net/qdjnv6jn/)

#### If the animation is in loop it will be called multiple times
```javascript
var animation = new CC.Animation(function(step){
    console.log(step);
}, 5);

CC.startLoop();

animation.then(function() {
    console.log("end of animation");
});

//you can register multiple callbacks
animation.then(function() {
    console.log("END!!!");
});

animation.loop();

setTimeout(function(){
    animation.pause()
}, 2000);
```
[Try this code](http://jsfiddle.net/n78bLpac/)