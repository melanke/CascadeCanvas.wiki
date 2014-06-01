### CC.Promise promise.then( Function callback [, Object context ])
With this method you can register a callback for when the promise is done. If the callback returns a promise you can chain another callback using then again. Is possible to pass another argument to tell who is calling the callback.

#### Chained promises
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

####You can pass arguments from done to then callbacks
```javascript
var p = new CC.Promise();

setTimeout(function(){
    p.done(1, "a");
}, 2000);

p.then(function(number, letter){
    
    console.log("number: "+number + " - letter: " + letter);
    // 1 - a
    
    var p2 = new CC.Promise();
    
    setTimeout(function(){
        p2.done(number+1, letter);
    }, 2000);
    
    return p2;
    
}).then(function(number, letter){
    
    console.log("number+1: "+number + " - letter: " + letter);
    // 2 - a
    
});
```
[Try this code](http://jsfiddle.net/2HMCX/)

####Informing the context
```javascript
var myObj = {
    attr: 2,
    func: function(sum){
        this.attr = this.attr + sum;
        console.log(this.attr);
    }
}; 

var p = new CC.Promise();

setTimeout(function(){
    p.done(5);
}, 2000);

p.then(myObj.func, myObj);
//we are calling the method 'func' of myObj, but if we don't tell the context it will never know who is 'this'
```
[Try this code](http://jsfiddle.net/T5Ldu/)