### CC.Animation CC.animationChain( CC.Animation[] animations )
let you create an animation that runs a sequence of animations, provide a number of steps for delay
```javascript
var x;

var anUp = new CC.Animation(function(){
    x++;
    console.log(x);
}, 80);

var anDown = new CC.Animation(function(){
    x--;
    console.log(x);
}, 80);

anUp.beforeStart(function(){
   x = 0; 
});

var animation = CC.animationChain([anUp, anDown, 160]);

CC.startLoop();
animation.loop();
```
[Try this code](http://jsfiddle.net/q2bxwqmn/)