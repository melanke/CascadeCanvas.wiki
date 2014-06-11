### bool CC.isNoKeyPressed( )
Returns true if there is no key pressed

#### Checking if is no key pressed
```javascript
setInterval(function(){
    
    if (!CC.isNoKeyPressed())
    {
        console.log("you are pressing a key");
    }
    
}, 1000);
```
[Try this code](http://jsfiddle.net/a7V6B/)