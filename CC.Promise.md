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
// but the more important, is that you can chain a promise into another,
// when a promise is done execute another code that returns another promise and so goes on.
```

### [[promise.then( )]]
Register a callback for the promise, can be used to chain promises too.
### [[promise.done( )]]
Notify that the promise is completed
### [[CC.when( )]]
An event listener that returns a promise
### [[CC.promiseJoin( )]]
Joins promises into a single promise to be done when all is done.
### [[CC.promiseChain( )]]
Chain methods that returns promises into a single promise, it is a shortcut for multiple 'then's
