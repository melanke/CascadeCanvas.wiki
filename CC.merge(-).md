### Object CC.merge( Object target [, Object arg1 ] [, Object argN ] )
Merge the contents of all arguments together into the first argument and returns it.
If you use jQuery you will notice it is similar to $.extend, except it always make a recursive merge.

#### Returns the first param, and both will be merged to other params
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

console.log(a === result); //true, they are the same
```
[Try this code](http://jsfiddle.net/L4LWk/)

#### A cooler example
```javascript
var a = {
    iam: "the first",
    ok: "i am replaceble"
};
var b = {
    iwant: "be merged",
    ok: "i will replace you"
};
var result = CC.merge(a, b);
var expected = {
    iam: "the first",
    iwant: "be merged",
    ok: "i will replace you"
};

//they are equals
console.log(result);
console.log(expected);
```
[Try this code](http://jsfiddle.net/2BCMk/)

####Merge deeply
```javascript
var a = {
    deep: {
        a: "a1",
        b: "b1",
        deeper: {
            z: "z1",
            y: "y1"
        }
    }
};
var b = {
    deep: {
        b: "b2",
        c: "c2",
        deeper: {
            y: "y2",
            x: "x2"
        }
    }
};
var result = CC.merge(a, b);
var expected = {
    deep: {
        a: "a1",
        b: "b2",
        c: "c2",
        deeper: {
            z: "z1",
            y: "y2",
            x: "x2"
        }
    }
};

//the result is right
console.log(result);
console.log(expected);
```
[Try this code](http://jsfiddle.net/6uY3R/)

####It accepts as many arguments you want
```javascript
var a = {
    iam: "the first",
    ok: "i am replaceble"
};
var b = {
    iwant: "be merged",
    ok: "i will replace you"
};
var c = {
    iwill: "be included too",
    ok: "i will replace you both :)"
};
var result = CC.merge(a, b, c);
var expected = {
    iam: "the first",
    iwant: "be merged",
    iwill: "be included too",
    ok: "i will replace you both :)"
};

//the result is right
console.log(result);
console.log(expected);
```
[Try this code](http://jsfiddle.net/n98Bw/)

####It is included as a method of Element, [[el.merge( )]]
```javascript
var a = CC.new("#a");
a.iam = "the first";
a.ok = "i am replaceble";

var b = {
    iwant: "be merged",
    ok: "i will replace you"
};

a.merge(b);

console.log(a.iam); //the first
console.log(a.ok); //i will replace you
console.log(a.iwant); //be merged
```
[Try this code](http://jsfiddle.net/jNbRY/)