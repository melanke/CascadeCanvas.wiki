### void resume()
Starts or resume the paused animation

```javascript
var x = 0;

var animation = new CC.Animation(function(){
    x++;
    console.log(x);
});

CC.startLoop();
animation.start();

setInterval(function(){
    //this can be done with togglePause too
    if (animation.isPlaying) {
        animation.pause();
    } else {
        animation.resume();
    }
}, 1000);
```
[Try this code](http://jsfiddle.net/opovj4dk/)