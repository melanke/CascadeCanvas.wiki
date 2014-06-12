### Unbindable CC.onKeysSequence( String[] keynames, int maxDelayBetweenKeys, Function action )
Triggers the action when the user press one key after another before the timeout. Use the [[keynames]] to specify which keys do you want for the sequence and the max delay between the keys. It returns a [[Unbindable]] to let you remove this listener.

#### Shoryuken!
```javascript
CC.onKeysSequence(["DOWN", "RIGHT", "Z"], 300, function() {
   console.log("SHORYUUUUKEN!!"); 
});
```
[Try this code](http://jsfiddle.net/Ueg9F/)