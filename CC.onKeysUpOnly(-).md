### Unbindable CC.onKeysUpOnly( String keys, Function action )
Bind an action to be triggered when the user was pressing only the specified keys and now has released one of them. Put the "[[Keynames]] + Separated + With + Plus" to make a shortcut. It returns a [[Unbindable]] to let you remove this listener.

#### Say Hello when user was pressing 'Ctrl + L' and now has released one of them
```javascript
CC.onKeysUpOnly("Ctrl + L", function() {
   console.log("Hello"); 
});
```
[Try this code](http://jsfiddle.net/hMAhU/)