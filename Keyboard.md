CC has great tools to identify which keys are pressed and execute some routine when something you want to detect on keyboard happen.

There is some events to help you to create specific key listeners but you will notice that the other methods for detecting key interactions are much easier to work with.

### Event "keydown"

If any key is pressed this event will be triggered and you can check the event callback param to know more about what happened.

```javascript
CC.bind("keydown", function(event) {
    console.log(event.keyCode);
});
```
[Try this code](http://jsfiddle.net/dy8jH/)

### Event "keyup"

If any key is released this event will be triggered and you can check the event callback param to know more about what happened.

```javascript
CC.bind("keyup", function(event) {
    console.log(event.keyCode);
});
```
[Try this code](http://jsfiddle.net/YBvSp/)

### [[Keynames]]
The name of the keys

### [[CC.isNoKeyPressed( )]]
Verify if there is no key pressed at all

### [[CC.isKeysPressed( )]]
Verify if the keys specified are pressed

### [[CC.isKeysPressedOnly( )]]
Verify if the only keys pressed are the specified

### [[CC.onKeysDown( )]]
When the specified keys are pressed calls an action

### [[CC.onKeysDownOnly( )]]
When only the specified keys are pressed calls an action

### [[CC.onKeysUpOnly( )]]
When only specified keys were pressed and one of them is released calls an action

### [[CC.onKeysSequence( )]]
When the keys sequence are pressed inside a time window calls an action. Good to know if the user pressed the keys to trigger an Shoryuken :)