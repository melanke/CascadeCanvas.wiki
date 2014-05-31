### Object CC.merge( Object target [, Object arg1 ] [, Object argN ] )
Merge the contents of all arguments together into the first argument and returns it.
If you use jQuery you will notice it is similar to $.extend, except it always make a recursive merge.

```javascript
var a = {};
var b = {
    iwant: "be merged"
};
var result = CC.merge(a, b);
var expected = {
    iwant: "be merged"
};

console.log(result == expected); //false, they are not the same

console.log(JSON.stringify(result) == JSON.stringify(expected)); //true, but they are equals

console.log(a === result); //true, they are the sam
```
[Try this code](http://jsfiddle.net/L4LWk/)