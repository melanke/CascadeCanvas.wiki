### Event "click"
Event triggered when the user clicks in the canvas
```javascript
CC.bind("click", function(event){
    var x = event.offsetX;
    var y = event.offsetY;
});
```
### Event "rightclick"
Event triggered when the user right click in the canvas
```javascript
CC.bind("rightclick", function(event){
    var x = event.offsetX;
    var y = event.offsetY;
});
```