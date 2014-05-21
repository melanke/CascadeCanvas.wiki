### Bool CC.isArray( subject )
Returns an Boolean true if the subject is an array or false if it is not.

#### Testing

```javascript

console.log(CC.isArray(  function(){}  )); //false
console.log(CC.isArray(  new Function()  )); //false
console.log(CC.isArray(  null  )); //false
console.log(CC.isArray(  ""  )); //false
console.log(CC.isArray(  "notempty"  )); //false
console.log(CC.isArray(  new String()  )); //false
console.log(CC.isArray(  0  )); //false
console.log(CC.isArray(  1  )); //false
console.log(CC.isArray(  -1  )); //false
console.log(CC.isArray(  0.5  )); //false
console.log(CC.isArray(  8e5  )); //false
console.log(CC.isArray(  new Number()  )); //false
console.log(CC.isArray(  "-12.34"  )); //false

console.log(CC.isArray(  []  )); //true
console.log(CC.isArray(  ["not", "empty"]  )); //true
console.log(CC.isArray(  new Array()  )); //true

console.log(CC.isArray(  {}  )); //false
console.log(CC.isArray(  {not: "empty"}  )); //false
console.log(CC.isArray(  new Object()  )); //false

var constructor = function(){}
console.log(CC.isArray(  new constructor()  )); //false

```
[try this code](http://jsfiddle.net/L8rqb/)