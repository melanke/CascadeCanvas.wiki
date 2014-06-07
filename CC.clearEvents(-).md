### void CC.clearEvents( )
Unbind all events.

#### Unbind all kind of events
```javascript
CC.bind("Eventname.namespace", function(){
    console.log("Ev1");
});

CC.bind("Eventname", function(){
    console.log("Ev2");
});

CC.bind("OtherEvent.namespace", function(){
    console.log("Ev3");
});

CC.bind("OtherEvent", function(){
    console.log("Ev4");
});

CC.clearEvents();

CC.trigger("Eventname");
CC.trigger("OtherEvent");
```
[Try this code](http://jsfiddle.net/J3GZb/)