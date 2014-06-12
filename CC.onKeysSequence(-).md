### Unbindable CC.onKeysSequence( String[] keynames, int maxDelayBetweenKeys, Function action )
When the user press one key after another before the timeout calls the action. It returns a [[Unbindable]] to let you remove this listener.

#### Shoryuken!
```javascript
CC.onKeysSequence(["DOWN", "RIGHT", "Z"], 300, function() {
   console.log("SHORYUUUUKEN!!"); 
});
```
[Try this code](http://jsfiddle.net/Ueg9F/)