### Bool CC.isObject( subject )
Returns true if the subject is an object and is not a function, string, number or array.

#### Testing

```javascript

console.log(CC.isObject(  function(){}  )); //false
console.log(CC.isObject(  new Function()  )); //false
console.log(CC.isObject(  null  )); //false
console.log(CC.isObject(  ""  )); //false
console.log(CC.isObject(  "notempty"  )); //false
console.log(CC.isObject(  new String()  )); //false
console.log(CC.isObject(  0  )); //false
console.log(CC.isObject(  1  )); //false
console.log(CC.isObject(  -1  )); //false
console.log(CC.isObject(  0.5  )); //false
console.log(CC.isObject(  8e5  )); //false
console.log(CC.isObject(  new Number()  )); //false
console.log(CC.isObject(  "-12.34"  )); //false
console.log(CC.isObject(  []  )); //false
console.log(CC.isObject(  ["not", "empty"]  )); //false
console.log(CC.isObject(  new Array()  )); //false

console.log(CC.isObject(  {}  )); //true
console.log(CC.isObject(  {not: "empty"}  )); //true
console.log(CC.isObject(  new Object()  )); //true

var constructor = function(){}
console.log(CC.isObject(  new constructor()  )); //true

```
[try this code](http://jsfiddle.net/ZY4Rr/)