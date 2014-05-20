### Bool CC.isString( subject )
Returns an Boolean true if the subject is a string or false if it is not.

#### Testing

```javascript

console.log(CC.isString(  function(){}  )); //false
console.log(CC.isString(  new Function()  )); //false
console.log(CC.isString(  null  )); //false

console.log(CC.isString(  ""  )); //true
console.log(CC.isString(  "notempty"  )); //true
console.log(CC.isString(  new String()  )); //true

console.log(CC.isString(  0  )); //false
console.log(CC.isString(  1  )); //false
console.log(CC.isString(  -1  )); //false
console.log(CC.isString(  0.5  )); //false
console.log(CC.isString(  8e5  )); //false
console.log(CC.isString(  new Number()  )); //false
console.log(CC.isString(  "-12.34"  )); //false
console.log(CC.isString(  []  )); //false
console.log(CC.isString(  ["not", "empty"]  )); //false
console.log(CC.isString(  new Array()  )); //false
console.log(CC.isString(  {}  )); //false
console.log(CC.isString(  {not: "empty"}  )); //false
console.log(CC.isString(  new Object()  )); //false

var constructor = function(){}
console.log(CC.isString(  new constructor()  )); //false

```
[try this code](http://jsfiddle.net/2C226/)