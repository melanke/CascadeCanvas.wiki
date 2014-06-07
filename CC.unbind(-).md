### void CC.unbind( String eventsStr [, Function action] )
Unbinds all binded events with the same specification, you can provide only the Eventname and it will unbind all events with that Eventname even with a namespace, you can provide only the Namespace and it will unbind all events with that Namespace doesn't matter the eventname, or you can provide both. Optionally you can provide the action you binded to be more specific.

#### Unbinding with eventname
```javascript
CC.bind("Eventname", function(){
    console.log("Call here");
});

CC.bind("Eventname.namespace", function(){
    console.log("And here");
});

CC.trigger("Eventname");

CC.unbind("Eventname");

//will not call again
CC.trigger("Eventname");
```
[try this code](http://jsfiddle.net/7N4Xt/)

#### Unbinding with namespace
```javascript
CC.bind("Eventname", function(){
    console.log("Call here");
});

CC.bind("Eventname.namespace", function(){
    console.log("And here");
});

CC.bind("Otherevent.namespace", function(){
    console.log("Aaaand here too");
});

CC.trigger("Eventname");
CC.trigger("Otherevent");

CC.unbind(".namespace");

CC.trigger("Eventname");
CC.trigger("Otherevent");
```
[Try this code](http://jsfiddle.net/hcVXg/1/)

#### Unbinding with both
```javascript
CC.bind("Eventname", function(){
    console.log("Call here");
});

CC.bind("Eventname.namespace", function(){
    console.log("And here");
});

CC.bind("Otherevent.namespace", function(){
    console.log("Aaaand here too");
});

CC.trigger("Eventname");
CC.trigger("Otherevent");

CC.unbind("Eventname.namespace");

CC.trigger("Eventname");
CC.trigger("Otherevent");
```
[Try this code](http://jsfiddle.net/9V44D/)

#### Unbinding with eventname and action
```javascript
var action1 = function(){
    console.log("Call here");
};

var action2 = function(){
    console.log("And here");
};

CC.bind("Eventname", action1);
CC.bind("Eventname", action2);

CC.trigger("Eventname");

CC.unbind("Eventname", action2);

CC.trigger("Eventname");
```
[Try this code](http://jsfiddle.net/WVzE3/)