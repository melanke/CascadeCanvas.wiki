### ElementList CC.areaSearch( Object area )
Returns the [[Element List]] inside of the specified area

In this example we create some "Gold" elements and select part of them with areaSearch to add "Red" class
```javascript
CC.def("Gold", function(){
    this.layers.base = { fill: { color: "gold" } };
});

CC.def("Red", function(){
    this.layers.base = { fill: { color: "red" } };
});

CC.level({
    Gold: [{
        x: 5,
        y: 5,
        w: 5,
        h: 5
    }, {
        x: 15,
        y: 5,
        w: 5,
        h: 5
    }, {
        x: 25,
        y: 5,
        w: 5,
        h: 5
    }, {
        x: 5,
        y: 15,
        w: 5,
        h: 5
    }, {
        x: 15,
        y: 15,
        w: 5,
        h: 5
    }, {
        x: 25,
        y: 15,
        w: 5,
        h: 5
    }, {
        x: 5,
        y: 25,
        w: 5,
        h: 5
    }, {
        x: 15,
        y: 25,
        w: 5,
        h: 5
    }, {
        x: 25,
        y: 25,
        w: 5,
        h: 5
    }]
});

CC.startLoop();

var list = CC.areaSearch({
    x: 12,
    y: 12,
    w: 50,
    h: 50
});

list.inherit("Red");
```
[Try this code](http://jsfiddle.net/0eo4rvvf/)

### Getting all elements fixed on a specific screen
```javascript
CC.def("Gold", function(){
    this.layers.base = { fill: { color: "gold" } };
});

CC.def("Red", function(){
    this.layers.base = { fill: { color: "red" } };
});

CC.new("Gold", {
    x: 5,
    y: 5,
    w: 5,
    h: 5, 
//this element will follow be fixed on screen named "CascadeCanvas"
    fixedOnScreen: "CascadeCanvas"
});

//this one is far from x:0
CC.new("Gold", {
    x: 2015,
    y: 5,
    w: 5,
    h: 5
});

CC.startLoop();

//we move the screen far from x:0 to find our second element
CC.screens[0].x = 2000;

//this search will not get the second element because it is far
var list = CC.areaSearch({
    x: 12,
    y: 12,
    w: 50,
    h: 50, 
//but it will get all elements fixed on "CascadeCanvas" screen
    includeFixedOnScreen: "CascadeCanvas"
});

list.inherit("Red");
```
[Try this code](http://jsfiddle.net/fhj7xx0e/)