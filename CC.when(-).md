### CC.Promise CC.when( String eventStr )
A promise is binded to an [[Event]] and when the event is triggered the promise is done and the event unbinded, this means it is called only once.
You can use the param eventsStr to bind an event like you do with the method [[CC.bind( )]].

####Starting the promise chain with CC.when
```javascript
var longTask = function(timeOfEvent){
    
    console.log("> long task");
    
    var p = new CC.Promise();
    
    setTimeout(function(){
        p.done(timeOfEvent);
    }, 2000);
    
    return p;
    
};

CC.when("EventName")
.then(longTask)
.then(longTask)
.then(function(timeOfEvent){
    console.log("event was called and all tasks executed");
});

CC.trigger("EventName", new Date());
```
[Try this code](http://jsfiddle.net/CLKhE/)

#### Chaining with promiseChain
```javascript
var longTask = function(timeOfEvent){
    
    console.log("> long task");
    
    var p = new CC.Promise();
    
    setTimeout(function(){
        p.done(timeOfEvent);
    }, 2000);
    
    return p;
    
};

CC.promiseChain([
    longTask,
    function(){ return CC.when("EventName") },
    longTask
])
.then(function(timeOfEvent){
    console.log("all tasks and events completed");
});

setTimeout(function() {
    CC.trigger("EventName", new Date());
}, 5000);
```
[Try this code](http://jsfiddle.net/92XMj/)

#### Starting simultaneously and waiting for all tasks and events to be completed
```javascript
var longTask = function(){
    
    console.log("> long task");
    
    var p = new CC.Promise();
    
    setTimeout(function(){
        p.done();
    }, 2000);
    
    return p;
    
};

//starts all tasks simultaneously and join all promises in one,
//when all is done 'then's callback is called
CC.promiseJoin([
    longTask(),
    CC.when("EventName"),
    longTask()
]).then(function(){
    console.log("event was called and all tasks executed");
});

CC.trigger("EventName", new Date());
``
`
[Try this code](http://jsfiddle.net/JrbTV/)