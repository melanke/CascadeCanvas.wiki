### bool CC.isKeysPressed( String keys )
Returns true if the specified keys are the only pressed. Put the "[[Keynames]] + Separated + With + Plus" to make a shortcut.

#### Verifying if the user pressed Ctrl + L + something OR just Ctrl + L
```javascript
setInterval(function(){
    
    if (CC.isKeysPressed("Ctrl + L"))
    {
        console.log("you are pressing Ctrl and L, maybe something more");
    }
    
    if (CC.isKeysPressedOnly("Ctrl + L"))
    {
        console.log("you are pressing only Ctrl and L");
    }
    
}, 1000);
```
[Try this code](http://jsfiddle.net/JJALt/)