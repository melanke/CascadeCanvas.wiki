### void CC.level( Object description )
Instantiate a lot of elements declaring the classes of them and the constructor params
```javascript
CC.def("GoldFill", function(){
    if (!this.layers.base)
    {
        this.layers.base = {};
    }
    
    this.layers.base.fill = { color: "gold" };
});

CC.def("RedStroke", function(opt){
    if (!this.layers.base)
    {
        this.layers.base = {};
    }
    
    this.layers.base.stroke = { color: "red" };
    
    if (opt.changeTheFillColorWith) {
        this.layers.base.fill = { 
            color: opt.changeTheFillColorWith };
    }
});

CC.level({
    GoldFill: [{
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
        x: 5,
        y: 15,
        w: 5,
        h: 5
    }],
    RedStroke: [{
        x: 25,
        y: 15,
        w: 5,
        h: 5
    }, {
        x: 15,
        y: 25,
        w: 5,
        h: 5,
        angle: 45 // <----
    }, {
        x: 25,
        y: 25,
        w: 5,
        h: 5
    }],
    "GoldFill RedStroke": [{
        x: 25,
        y: 5,
        w: 5,
        h: 5
    }, {
        x: 15,
        y: 15,
        w: 5,
        h: 5
    }, {
        x: 5,
        y: 25,
        w: 5,
        h: 5,
        changeTheFillColorWith: "blue" //custom param
    }]
});

CC.startLoop();
```
[Try this code](http://jsfiddle.net/9wq4vhnr/)

### void CC.level( String[][] tiles, int startX, int startY, int tileW, int tileH )
Instantiate a lot of elements in tile-based pattern
```javascript
CC.def("GF", function(){
    if (!this.layers.base)
    {
        this.layers.base = {};
    }
    
    this.layers.base.fill = { color: "gold" };
});

CC.def("OF", function(){
    if (!this.layers.base)
    {
        this.layers.base = {};
    }
    
    this.layers.base.fill = { color: "orange" };
});

CC.def("RS", function(opt){
    if (!this.layers.base)
    {
        this.layers.base = {};
    }
    
    this.layers.base.stroke = { color: "red" };
});

CC.def("GS", function(opt){
    if (!this.layers.base)
    {
        this.layers.base = {};
    }
    
    this.layers.base.stroke = { color: "green" };
});

CC.level([
    ["GF",    "OF",    "GF RS"],
    ["OF",    "GF GS", "GS"],
    ["",      "RS OF", "RS"]
], 8, 8, 16, 16);

CC.startLoop();
```
[Try this code](http://jsfiddle.net/r207pu79/)