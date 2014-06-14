### void CC.startLoop( )
Starts the loop routine. Used to start the game/application after the initialization or resume when it is stopped. Only the events based on 'enterframe' will start, the other events was already working.

#### Using start and stop in a game
```javascript
//click anywhere to stop and start the loop
CC.bind("click", function(){
    if (CC.isRunning()) {
        CC.stopLoop();
    } else {
        CC.startLoop();
    }
});

CC.def("Ball", function(opt) {

    var el = this;
    var acc = opt.initialAcceleration;
    var accIncrement = 0.7
    
    CC.bind("enterframe", function(){
        
        if (el.y < opt.centerY) {
            acc += accIncrement;
        } else {
            acc -= accIncrement;
        }
        
        el.y+= acc;
        
    });
    
    this.layers = {
        base: { 
            shape: "circle", 
            fill: { color: opt.color }
        }
    };
    
});

CC.new("Ball", {
    x: 10,
    y: 60,
    w: 5,
    h: 5,
    centerY: 80,
    initialAcceleration: 10,
    color: "blue"
});

CC.new("Ball", {
    x: 20,
    y: 40,
    w: 5,
    h: 5,
    centerY: 60,
    initialAcceleration: 5,
    color: "green"
});

CC.startLoop();
```
[Try this code](http://jsfiddle.net/a6nT2/)