### CC.Promise CC.promiseJoin(CC.Promise[] promises)
Joins promises into a single promise to be done when all is done.



![](http://i.imgur.com/fqObg50.png)



#### The tasks are working in parallel and when all are completed the result promise is done
```javascript
var longTask1 = function()
{
    console.log("task 1 started");
    var p = new CC.Promise();
    
    setTimeout(function(){
        console.log("task 1 completed");
        p.done();
    }, 1000);
    
    return p;
};

var longTask2 = function()
{
    console.log("task 2 started");
    var p = new CC.Promise();
    
    setTimeout(function(){
        console.log("task 2 completed");
        p.done();
    }, 3000);
    
    return p;   
};

var longTask3 = function()
{
    console.log("task 3 started");
    var p = new CC.Promise();
    
    setTimeout(function(){
        console.log("task 3 completed");
        p.done();
    }, 2000);
    
    return p;
};


var p1 = longTask1();
var p2 = longTask2();
var p3 = longTask3();

var px = CC.promiseJoin([p1, p2, p3]);

px.then(function(){
    console.log("all tasks are completed");
});
```
[Try this code](http://jsfiddle.net/WLWp7/)