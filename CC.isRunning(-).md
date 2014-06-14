### bool CC.isRunning( )
Returns true if the gameloop is active.

#### Testing with start and stop
```javascript
console.log(CC.isRunning()); //false

CC.startLoop();

console.log(CC.isRunning()); //true

CC.stopLoop();

console.log(CC.isRunning()); //false

CC.stopLoop();

console.log(CC.isRunning()); //false

CC.startLoop();

console.log(CC.isRunning()); //true

CC.startLoop();

console.log(CC.isRunning()); //true
```
[Tru this code](http://jsfiddle.net/6DAtN/)