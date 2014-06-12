### Unbindable CC.onKeysDownOnly( String keys, Function action )
Bind an action to be triggered when only the specified keys are pressed. Put the "[[Keynames]] + Separated + With + Plus" to make a shortcut. It returns a [[Unbindable]] to let you remove this listener.

#### Say Hello when user press 'Ctrl + L + something' and say 'Welcome' when user press only 'Ctrl + L'
```javascript
CC.onKeysDown("Ctrl + L", function() {
   console.log("Hello"); 
});

CC.onKeysDownOnly("Ctrl + L", function() {
   console.log("Welcome"); 
});
```
[Try this code](http://jsfiddle.net/3jqQv/)