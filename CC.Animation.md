Every [[Animation]] is a CC.Animation object, this way you can declare a looper function to iterate every "enterframe" event and use this animation with any speed and easing you want. There is two ways to create an animation looper:

### Fixed Length Looper
```javascript
var looperFixed = function(pct, otherParams) {
    console.log("pct: " + pct); //goes from 0 to 100 and is controlled by the totalsteps in animation
};
```

### Constructor( Function[] loopers, Number totalsteps [, String easing] [, Object params])
Constructs an animation with a single or multiple fixed length loopers to start at the same time; the number of steps this animation will take; [easing](CC.easing) effect and params to be passed to the loopers

```javascript
var animation = new CC.Animation(looperFixed, 50, "easyin");

CC.startLoop();
animation.start();
```
[Try this code](http://jsfiddle.net/e109damy/1/)

### Autostop Looper
```javascript 
var looperAutostop = function(step, otherParams) {
    console.log("step: " + step); //the animation will continue forever

    if (step >= 40) {
        return false; //until the function returns false
    }
};
```

### Constructor( Function[] loopers [, Object params])
Constructs an animation with a single or multiple autostop loopers to start at the same time and params to be passed to the loopers

```javascript
var animation = new CC.Animation(looperAutostop);

CC.startLoop();
animation.start();
```
[Try this code](http://jsfiddle.net/kfwso10u/)

### animation.isPlaying
A boolean, true if the animation is playing, false if it is paused or never started

### [[animation.then]]
Register callbacks, functions to be called when the animation completes

### [[animation.beforeStart]]
Register a function to be called when the animation is about to start

### [[animation.removeCallback]]
Removes a callback registered with animation.then

### [[animation.done]]
Completes the animation

### [[animation.resume]]
Starts or resume the paused animation

### [[animation.pause]]
Pauses the animation

### [[animation.togglePause]]
If the animation is paused it resume it, if the animation is playing it pauses it

### [[animation.start]]
Starts the animation from the beginning

### [[animation.loop]]
Makes the animation start from beginning and loop itself forever until pause is called