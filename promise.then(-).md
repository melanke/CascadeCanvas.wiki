//TODO

```javascript
var p = new CC.Promise();

setTimeout(function(){
    p.done();
}, 2000);

p.then(function(){
    
    console.log("heya");
    
    var p2 = new CC.Promise();
    
    setTimeout(function(){
        p2.done();
    }, 2000);
    
    return p2;
    
}).then(function(){
    
    console.log("hoyo");    
    
});
```
[Try this code](http://jsfiddle.net/DkYyD/)