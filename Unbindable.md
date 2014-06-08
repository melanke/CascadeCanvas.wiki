Unbindable is an object returned by CC.binder to help to unbind an event.

#### Unbinding
```javascript
var ev = CC.bind("Eventname", function(){
    console.log("not called");
});

ev.unbind();

CC.trigger("Eventname");
```
[Try this code](http://jsfiddle.net/QHaNX/)