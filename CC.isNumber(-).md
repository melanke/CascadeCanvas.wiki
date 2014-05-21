### Bool CC.isNumber( subject )
Returns an Boolean true if the subject is a number or false if it is not.

#### Testing

```javascript

console.log(CC.isNumber(  function(){}  )); //false
console.log(CC.isNumber(  new Function()  )); //false
console.log(CC.isNumber(  null  )); //false
console.log(CC.isNumber(  ""  )); //false
console.log(CC.isNumber(  "notempty"  )); //false
console.log(CC.isNumber(  new String()  )); //false

console.log(CC.isNumber(  0  )); //true
console.log(CC.isNumber(  1  )); //true
console.log(CC.isNumber(  -1  )); //true
console.log(CC.isNumber(  0.5  )); //true
console.log(CC.isNumber(  8e5  )); //true
console.log(CC.isNumber(  new Number()  )); //true
console.log(CC.isNumber(  "-12.34"  )); //true

console.log(CC.isNumber(  []  )); //false
console.log(CC.isNumber(  ["not", "empty"]  )); //false
console.log(CC.isNumber(  new Array()  )); //false
console.log(CC.isNumber(  {}  )); //false
console.log(CC.isNumber(  {not: "empty"}  )); //false
console.log(CC.isNumber(  new Object()  )); //false

var constructor = function(){}
console.log(CC.isNumber(  new constructor()  )); //false

```
[try this code](http://jsfiddle.net/QuJJ8/)