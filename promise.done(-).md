### void promise.done()
Notify that the promise is completed calling all callbacks registered with [[promise.then( )]].

#### Notifying all
```javascript
var p = new CC.Promise();

setTimeout(function(){
    p.done();
}, 2000);

p.then(function(){
 
    console.log("moqueca");
    
});

p.then(function(){
 
    console.log("feijoada");
    
});
```
[Try this code](http://jsfiddle.net/baFB6/)

####Passing parameters
```javascript
var p = new CC.Promise();

setTimeout(function(){
    p.done("passing", "parameters");
}, 2000);

p.then(function(x1, x2){
 
    console.log("x1: " + x1 + " - x2: " + x2);
    
});
```
[Try this code](http://jsfiddle.net/gwf5x/)