### CC.easing
Easing functions specify the speed at which an animation progresses at different points within the animation

```javascript
var subject = CC.new("#subject", {
    x: 30,
    y: 30,
    w: 30,
    h: 30
});

subject.layers = {
    rectangle: {
        fill: { color: "orange"  }
    }
};

CC.startLoop();

var easing;

//easing = "easeInElastic";
easing = "easeOutElastic";
//easing = "easeInOutElastic";
//easing = "easeInBack";
//easing = "easeOutBack";
//easing = "easeInOutBack";
//easing = "easeInBounce";
//easing = "easeOutBounce";
//easing = "easeInOutBounce";
//easing = "linear";
//easing = "easeInQuad";
//easing = "easeOutQuad";
//easing = "easeInOutQuad";
//easing = "easeInCubic";
//easing = "easeOutCubic";
//easing = "easeInOutCubic";
//easing = "easeInQuart";
//easing = "easeOutQuart";
//easing = "easeInOutQuart";
//easing = "easeInQuint";
//easing = "easeOutQuint";
//easing = "easeInOutQuint";
//easing = "easeInSine";
//easing = "easeOutSine";
//easing = "easeInOutSine";
//easing = "easeInExpo";
//easing = "easeOutExpo";
//easing = "easeInOutExpo";
//easing = "easeInCirc";
//easing = "easeOutCirc";
//easing = "easeInOutCirc";

new CC.Animation(function(pct){
    subject.x = 30 + (2*pct);
}, 150, easing).start();
```
[Try this code](http://jsfiddle.net/e5thvd3o/)