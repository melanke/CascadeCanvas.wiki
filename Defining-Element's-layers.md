### Shape: Default (rect)

If we don't specify the shape it will be rect anyway

[Try this code](http://jsfiddle.net/rwp9awo1/)

<table><tr><td><pre lang="javascript">
var el = CC.new("", {
    x: 50,
    y: 50,
    w: 100,
    h: 100
});

el.layers = {
    base: {
        fill: { color: "orange"  }
    }
};

CC.startLoop();
</pre></td><td>
<img src="http://i.imgur.com/w4MQ2Ih.png"/>
</td></tr></table>

### Shape: rect
[Try this code](http://jsfiddle.net/rwp9awo1/1/)

<table><tr><td><pre lang="javascript">
var el = CC.new("", {
    x: 50,
    y: 50,
    w: 100,
    h: 100
});

el.layers = {
    base: {
        shape: "rect",
        fill: { color: "blue"  }
    }
};

CC.startLoop();
</pre></td><td>
<img src="http://i.imgur.com/FYoNZgi.png"/>  
</td></tr></table>


### Shape: circle
Circles are always circles, not ellipses, doesn't matter the height, it's the width that tells the diameter.
If you want to make a **ellipse** you should use [scale](#scale)

[Try this code](http://jsfiddle.net/rwp9awo1/2/)

<table><tr><td><pre lang="javascript">
var el = CC.new("", {
    x: 50,
    y: 50,
    w: 100,
    h: 100
});

el.layers = {
    base: {
        shape: "circle",
        fill: { color: "red"  }
    }
};

CC.startLoop();
</pre></td><td>
<img src="http://i.imgur.com/k2AtjLI.png"/>  
</td></tr></table>


### Shape: text

You can also specify the [font](#font) to change the size and style

[Try this code](http://jsfiddle.net/rwp9awo1/3/)

<table><tr><td><pre lang="javascript">
var el = CC.new("", {
    x: 50,
    y: 50,
    w: 100,
    h: 100
});

el.layers = {
    base: {
        shape: "text",
        text: "Cascade\nCanvas",
        fill: { color: "green"  }
    }
};

CC.startLoop();
</pre></td><td>
<img src="http://i.imgur.com/aKgT63c.png"/>  
</td></tr></table>


### Shape: number\[ \]\[ \] (polygon)

Provide a number matrix to make a polygon, the points coordinates will be relative to the element's x and y

[Try this code](http://jsfiddle.net/rwp9awo1/4/)

<table><tr><td><pre lang="javascript">
var el = CC.new("", {
    x: 50,
    y: 50
});

//W and H doesn't matter in this
//case, but you can provide them
//for other purposes if you want

el.layers = {
    base: {
        shape: [  
            [0,0],
            [100,100],
            [0,100]
        ],
        fill: { color: "purple"  }
    }
};

CC.startLoop();
</pre></td><td>
<img src="http://i.imgur.com/jjyxvSV.png"/>  
</td></tr></table>



### Fill Color

In this example we create multiple layers with the fill color specified differently from each other, notice the 'sea' layer is semitransparent, only the fill will be semitransparent, but you can set the entire layer semitransparent with [alpha](#alpha).

[Try this code](http://jsfiddle.net/rwp9awo1/5/)

<table><tr><td><pre lang="javascript">
var el = CC.new("", {
    x: 50,
    y: 50,
    w: 100,
    h: 100
});

el.layers = {
    sun: {
        fill: { 
            color: "yellow" 
        },
        offsetX: -10,
        offsetY: -10
    },
    heart: {
        fill: { 
            color: "rgb(255,0,0)" 
        }
    },
    grass: {
        fill: { 
            color: "#00ff00" 
        },
        offsetX: 10,
        offsetY: 10
    },
    sea: {
        fill: { 
            color: "rgba(0, 0, 255, 0.5)" 
        },
        offsetX: 20,
        offsetY: 20
    }
};

CC.startLoop();
</pre></td><td>
<img src="http://i.imgur.com/KqN1AUv.png"/>  
</td></tr></table>



### Fill LinearGradient

In this example we have not specified the start and end position of the gradient, by default it will be [0,0] and [100,0]. You should provide colors to the color stops (`0`, `1` in this example), the colors can be specified as explained in [Fill Color](#fill-color).

[Try this code](http://jsfiddle.net/rwp9awo1/6/)

<table><tr><td><pre lang="javascript">
var el = CC.new("", {
    x: 50,
    y: 50,
    w: 100,
    h: 100
});

el.layers = {
    base: {
        fill: { 
            linearGradient: {
                0: "red",
                1: "yellow"
            }
        }
    }
};

CC.startLoop();
</pre></td><td>
<img src="http://i.imgur.com/bzheGYw.png"/>  
</td></tr></table>

#### Mode detailed example

In this example we create 2 layers with the start and end, this attributes should be a number array of x and y position from `0` to `100`, where 100 is the full size of the layer

[Try this code](http://jsfiddle.net/rwp9awo1/7/)

<table><tr><td><pre lang="javascript">
var el = CC.new("", {
    x: 50,
    y: 50,
    w: 100,
    h: 100
});

el.layers = {
    //vertical gradient with 
    //only the end param because
    //start is [0,0]
    leftone: {
        fill: { 
            linearGradient: {
                end: [0,100],
                0: "red",
                1: "yellow"
            }
        },
        w: 50
    },
    
    //diagonal gradient with a
    //black color in the middle
    //you can specify multiple colors
    //using decimal numbers.
    //0 is always the first point
    //1 is always the last point
    rightone: {
        fill: { 
            linearGradient: {
                start: [100,0],
                end: [0,100],
                0: "blue",
                "0.5": "black",
                1: "red"
            }
        },
        w: 50,
        offsetX: 50
    }
};

CC.startLoop();
</pre></td><td>
<img src="http://i.imgur.com/x1aWNP2.png"/>  
</td></tr></table>

#### Fill RadialGradient

`innerCircle` and `outerCircle` defines the positions of the points of the gradient, by default they are `{centerX: 50, centerY: 50, radius: 0}` and `{centerX: 50, centerY: 50, radius: 100}` respectively.

[Try this code](http://jsfiddle.net/rwp9awo1/8/)

<table><tr><td><pre lang="javascript">
var el = CC.new("", {
    x: 50, y: 50, w: 200, h: 200
});

el.layers = {
    lefty: {
        fill: { 
            radialGradient: {
                0: "black",
                "0.1": "red",
                "0.9": "#600",
                1: "gold",
                innerCircle: {
                    centerX: 60,
                    centerY: 60,
                    radius: 5
                },
                outerCircle: {
                    centerX: 40,
                    centerY: 40,
                    radius: 50
                }
            }
        }
    }
};

CC.startLoop();
</pre></td><td>
<img src="http://i.imgur.com/77Ph7Cq.png"/>  
</td></tr></table>

