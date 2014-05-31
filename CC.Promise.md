CascadeCanvas implements a simplified version of the Promise pattern to work with asynchronous tasks.
Promises are tricky at first, hard to understand, but when you do it will help to organize those routines that you need a callback after another and your code became illegible.

```javascript
//  Basically, you create a Promise
var p = new CC.Promise();

//  and tell the Promise is done after your long task is completed
setTimeout(function(){
    p.done();
}, 5000);

//  Anyone that have this promise can attach a callback
p.then(function(){
    //the promise is done
});

```
//TODO conclude explanation

### [[promise.then( )]]
### [[promise.done( )]]
### [[CC.when( )]]
### [[CC.promiseJoin( )]]
### [[CC.promiseChain( )]]
