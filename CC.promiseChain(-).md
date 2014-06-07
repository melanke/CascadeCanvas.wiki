### CC.Promise CC.promiseChain( Function[] tasks [, Object[] argsOfFirstTask] )
Chain methods that returns promises into a single promise, it is a shortcut for multiple 'then's
It is also possible to pass the arguments for the first method

![](http://i.imgur.com/Vw0UXSw.png)

#### Chaining long tasks that can only start after the other
```javascript
var killThePig = function(pig)
{
    
    console.log("killing the pig ("+pig+")");
    var p = new CC.Promise();
    
    setTimeout(function(){
        console.log("pig is dead");
        p.done("dead" + pig);
    }, 1000);
    
    return p;
};

var cutInPieces = function(deadpig)
{
    console.log("cutting in pieces ("+deadpig+")");
    var p = new CC.Promise();
    
    setTimeout(function(){
        var pieces = deadpig.split('');
        console.log("cutted");
        p.done(pieces);
    }, 3000);
    
    return p;   
};

var makeBacon = function(pieces)
{
    console.log("making bacon ("+pieces+")");
    var p = new CC.Promise();
    
    setTimeout(function(){
        var bacon = pieces[4] + "-bacon";
        console.log("bacon is done");
        p.done(bacon);
    }, 2000);
    
    return p;
};

var px = CC.promiseChain([killThePig, cutInPieces, makeBacon],
                         ["pig"]);

px.then(function(bacon){
    console.log("hmmm delicious! ("+bacon+")");
});
```
[Try this code](http://jsfiddle.net/6yEN8/2/)