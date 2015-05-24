### CC.Animation CC.layerAnimation( Element element, Object options )
let you transform one layer to another making use of tween technic. Provide the element and the options:
```
{
    target: {}, // layer that will be changed
    origin: {}, //original layer, should not change until the animation is playing, could be a target copy
    destination: {}, //the final desired result, should not change until the animation is playing
    steps: 80, //how many frames it will take to finish
    easing: "easeInQuad" //easing effect to be used
}
```
Consider using [[el.toggleLayers( )]] or [[el.animateLayer( )]], it is easier to use.

```javascript
var subject = CC.new("#subject", {
    x: 50,
    y: 50,
    w: 100,
    h: 100
});

subject.layers = {
    from: {
        shape: "rect",
        fill: { color: "orange"  },
        angle: 45
    }
};

CC.startLoop();

var opt = {
    target: {},
    origin: subject.layers.from,
    destination: {
        shape: "circle",
        fill: { color: "red"  }
    },
    steps: 100
};

subject.layers.from = opt.target;

var animation = CC.layerAnimation(subject, opt)
animation.start();
```
[Try this code](http://jsfiddle.net/bz2qp50h/)