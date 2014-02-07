### Unbindable CC.bind( String eventsStr, Function action )
With a string parameter that represents the event specification, and a function param that represents the action to be executed when the event is triggered, returns an [[Unbindable]] to undo this operation.
The eventsStr may have "AnEventName.AndNamespace".

#### Without Namespace

```javascript
CC.bind("Eventname", function(){
    console.log("Call here");
});

CC.bind("Eventname", function(){
    console.log("And here");
});

CC.trigger("Eventname");
```
[try this code](http://jsfiddle.net/gUVrC/)