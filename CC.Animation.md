Every Animation is a CC.Animation object, this way you can declare a looper function to iterate every "enterframe" event and use this animation with any speed and easing you want. There is two ways to create an animation looper:

### Fixed Length Looper
```javascript
var looperFixed = function(pct, otherParams) {
    console.log("pct: " + pct); //goes from 0 to 100 and is controlled by the totalsteps in animation
};
```

### Constructor( Function[] loopers, Number totalsteps [, String easing] [, Object params])
Constructs an animation with a single or multiple loopers to start at the same time; the number of steps this animation will take; [easing](CC.easing) effect and params to be passed to the loopers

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
Constructs an animation with a single or multiple loopers to start at the same time and params to be passed to the loopers

```javascript
var animation = new CC.Animation(looperAutostop);

CC.startLoop();
animation.start();
```
[Try this code](http://jsfiddle.net/kfwso10u/)

### [[animation.then]]
Register callbacks, functions to be called when the animation completes