CC.Color is a class to simplify color manipulation, it has a constructor where you put the color information and you can get the color values in RGB, CYMK and "css text format". You can also mix different colors and get a result.

### Creating colors
```javascript
var c

c = new CC.Color("darkorange");
console.log("darkorange", c.R, c.G, c.B, "str->RGB");

c = new CC.Color("#669933");
console.log("#669933", c.C, c.M, c.Y, c.K, "str->CMYK");

c = new CC.Color("rgb(120, 220, 70)");
console.log("rgba(120,220,70)", c.R, c.G, c.B, "str->RGB");

c = new CC.Color([200, 100, 150]);
console.log("[200,100,150]", c.str, "RGB->str");

c = new CC.Color([140, 80, 240, 0.5]);
console.log("[140,80,240,0.5]", c.R, c.G, c.B, c.A, "RGBA");

c = new CC.Color([0.6, 0.4, 0.8, 0.2, 0.7]);
console.log("[0.6,0.4,0.8,0.2,0.7]", c.C, c.M, c.Y, c.K, c.A, "CMYKA");

c = new CC.Color();
console.log("empty", c.valid, c.R, "invalid color");
```
[Try this code] (http://jsfiddle.net/ofh7sLfg/)

### color.mixWith
Mix one color to another based on its CMYKA value
```javascript
var yellow = new CC.Color("yellow");
var red = new CC.Color("red");
var orange = red.mixWith(yellow);

var sample = CC.new("", {
    x: 10, y: 10, w: 100, h: 100
});

sample.layers.base = {
    fill: { color: orange.str }  
};

CC.startLoop();
```
[Try this code](http://jsfiddle.net/d9L4o7g7/)