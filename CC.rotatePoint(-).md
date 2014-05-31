### Object CC.rotatePoint( Object point, Object anchor, float angle )
Returns the coordinates (x and y) of the point rotated based on given anchor and the amount of angle informed.
Both point and anchor may be a object with x and y atributes or an array where the first position is x and the second is y.

#### Rotating 45 degrees
```javascript
var point = [100, 100];
var anchor = [0, 100];
var angle = 45;
var result = CC.rotatePoint(point, anchor, angle);

console.log(result);
/*{
    x: 71,
    y: 29
}*/


/* visual representation */

CC.def("Blackbox", function(){
    this.layers = {
        base: {
            offsetX: -8,
            offsetY: -8,
            shape: "circle",
            fill: { color: "black" }
        }
    };
    this.w = 16;
    this.h = 16;
});

//ORIGINAL POINT IN BLACK
CC.new("Blackbox", {
    x: point[0],
    y: point[1]
});

//ANCHOR POINT IN GREEN
CC.new("Blackbox", {
    x: anchor[0],
    y: anchor[1]
}).layers.base.fill.color = "#0f0";

//RESULT POINT IN RED
CC.new("Blackbox", {
    x: result.x,
    y: result.y
}).layers.base.fill.color = "#f00";

CC.startLoop();
```
[Try this code](http://jsfiddle.net/GrHCL/)

#### Rotating 90 degrees

```javascript
var point = {x: 100, y: 100};
var anchor = {x: 0, y: 100};
var angle = 90;
var result = CC.rotatePoint(point, anchor, angle);

console.log(result);
/*{
    x: 0,
    y: 0
}*/


/* visual representation */

CC.def("Blackbox", function(){
    this.layers = {
        base: {
            offsetX: -8,
            offsetY: -8,
            shape: "circle",
            fill: { color: "black" }
        }
    };
    this.w = 16;
    this.h = 16;
});

//ORIGINAL POINT IN BLACK
CC.new("Blackbox", point);

//ANCHOR POINT IN GREEN
CC.new("Blackbox", anchor).layers.base.fill.color = "#0f0";

//RESULT POINT IN RED
CC.new("Blackbox", result).layers.base.fill.color = "#f00";

CC.startLoop();
```
[Try this code](http://jsfiddle.net/penNL/)