### Shape: Default (rect)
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
If you want to make a **ellipse** you should use [scale](#Scale)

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

You can also specify the [font](#Font) to change the size and style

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