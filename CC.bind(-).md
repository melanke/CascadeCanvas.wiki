### Unbindable CC.bind( String eventsStr, Function action )
With a string parameter that represents the event specification, and a function param that represents the action to be executed when the event is triggered, returns an [[Unbindable]] to undo this operation.
The eventsStr may have "AnEventName.AndNamespace".

#### Binding Just with eventname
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

#### Binding with namespace and passing parameters
```javascript
//binding with namespace allow you to get all events of Eventname
//and you get the events with specific namespace

CC.bind("Eventname.namespace", function(param1){
    console.log("Call here ("+param1+")");
});

CC.bind("Eventname", function(param1){
    console.log("And here ("+param1+")");
});

CC.trigger("Eventname", "withoutnamespace");


CC.trigger("Eventname.namespace", "withnamespace");
```
[Try this code](http://jsfiddle.net/pLzKK/)