CC has great tools to identify which keys are pressed and execute some routine when something you want to detect on keyboard happen.

### Event "keydown"
If any key is pressed this event will be triggered and you can check the event callback param to know more about what happened.
```javascript
CC.bind("keydown", function(event) {
    console.log(event.keyCode);
});
```
[Try this code](http://jsfiddle.net/dy8jH/)

### Event "keyup"
### [[CC.isNoKeyPressed( )]]
### [[CC.isKeysPressed( )]]
### [[CC.isKeysPressedOnly( )]]
### [[CC.onKeysDown( )]]
### [[CC.onKeysDownOnly( )]]
### [[CC.onKeysUpOnly( )]]
### [[CC.onKeysSequence( )]]