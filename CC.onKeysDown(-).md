### Unbindable CC.onKeysDown( String keys, Function action )
Bind an action to be triggered when all specified keys are pressed. Put the "[[Keynames]] + Separated + With + Plus" to make a shortcut. It returns a [[Unbindable]] to let you remove this listener.

#### Say Hello when user press Ctrl + L
```javascript
CC.onKeysDown("Ctrl + L", function() {
   console.log("Hello"); 
});
```
[Try this code](http://jsfiddle.net/espmv/)