### Bool CC.isFunction( subject )
Returns an Boolean true if the subject is a function or false if it is not.

#### Testing

```javascript

console.log(CC.isFunction(  function(){}  )); //true
console.log(CC.isFunction(  new Function();  )); //true

console.log(CC.isFunction(  null  )); //false
console.log(CC.isFunction(  ""  )); //false
console.log(CC.isFunction(  "notempty"  )); //false
console.log(CC.isFunction(  new String()  )); //false
console.log(CC.isFunction(  0  )); //false
console.log(CC.isFunction(  1  )); //false
console.log(CC.isFunction(  -1  )); //false
console.log(CC.isFunction(  0.5  )); //false
console.log(CC.isFunction(  8e5  )); //false
console.log(CC.isFunction(  new Number()  )); //false
console.log(CC.isFunction(  "-12.34"  )); //false
console.log(CC.isFunction(  []  )); //false
console.log(CC.isFunction(  ["not", "empty"]  )); //false
console.log(CC.isFunction(  new Array()  )); //false
console.log(CC.isFunction(  {}  )); //false
console.log(CC.isFunction(  {not: "empty"}  )); //false
console.log(CC.isFunction(  new Object()  )); //false

var constructor = function(){}
console.log(CC.isFunction(  new constructor()  )); //false

```
[try this code](http://jsfiddle.net/6RC54/)