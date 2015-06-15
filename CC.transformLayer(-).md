### void CC.transformLayer( Element element, Object options, float percentage )
Makes a transition between 2 layers, making a halfway based on the percentage. The element is used only to get the default values when the layers don't have them specified, the options are explained below, the percentage is the amount of usage of "destination" on top of "origin"
```
{
    target: {}, // layer that will be changed, this layer will became the halfway between origin and destination
    origin: {}, //the first layer of the mix
    destination: {} //the second layer of the mix
}
```
I this example we use 50%, try to change this value
```javascript
var el = CC.new("", {
    x: 10,
    y: 10,
    w: 100,
    h: 100
});

el.layers.base = {};

var options = {
    target: el.layers.base,
    origin: {
        fill: { color: "red" },
        stroke: { color: "yellow", thickness: 3 }
    }, destination: {
        fill: { color: "blue" },
        stroke: { color: "red", thickness: 3 }
    }
};

CC.transformLayer(el, options, 50);

CC.startLoop();
```
[Try this code](http://jsfiddle.net/k9nfkrea/)