### void CC.trigger( String eventStr [, Object arg1 ] [, Object argN ] )
Triggers the actions binded to the events with the same specification of eventStr which is the same "Eventname.Namespace"

#### Triggers all bindings of same Eventname
```javascript
CC.bind("Eventname", function(){
    console.log("Call here");
});

CC.bind("Eventname.namespace", function(){
    console.log("And here");
});

CC.trigger("Eventname");
```
[Try this code](http://jsfiddle.net/vB2Cp/)

#### Triggers the bindings of same Eventname and namespace
```javascript
CC.bind("Eventname", function(){
    console.log("don't call here");
});

CC.bind("Eventname.namespace", function(){
    console.log("but here");
});

CC.trigger("Eventname.namespace");
```
[Try this code](http://jsfiddle.net/MyD7k/1/)

#### Passing parameters
```javascript
CC.bind("Eventname", function(param1, param2){
    console.log("param1: "+param1);
    console.log("param2: "+param2);
});

CC.trigger("Eventname", "abc", "123");
```
[Try this code](http://jsfiddle.net/sYY4R/)
