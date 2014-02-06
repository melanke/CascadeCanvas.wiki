### Element CC.new( [ String specs ] [, Obj opts ] );
With a String param that represents the specification and an optional Object param that represents the constructor param, returns the new [[Element]].
The specification may contain "ClassNames SeparatadBySpace #AndAnIdName".
The options are an object with information to pass to constructor, the [[Element]] constructor accept ```x, y, w, h, angle, anchor, flip, hidden, zIndex, fixedOnScreen``` attributes to be set to the element.

#### Basic usage
```javascript
var element = CC.new();
console.log(element.id); //will prompt undefined

var elId1 = CC.new("#Id1");
console.log(elId1.id); //will prompt #Id1

var elClass1 = CC.new("Class1");
console.log(JSON.stringify(elClass1.classes)); 
//will prompt {"Class1":{"constructors":[]}}

var elClass1AndClass2 = CC.new("Class1 Class2");
console.log(JSON.stringify(elClass1AndClass2.classes)); 
//will prompt {"Class1":{"constructors":[]}, "Class2":{"constructors":[]}}
```
[try this code](http://jsfiddle.net/J8Ck9/1/)

#### Passing params to be set to Element's attributes
```javascript
var element = CC.new("#Id1 Class1", {
    //passing some attributes to constructor
    x: 30,
    y: 40,
    w: 10,
    h: 5
});

console.log(element.y);//will prompt 40
console.log(element.id);//will prompt #Id1
console.log(JSON.stringify(element.classes)); 
//will prompt {"Class1":{"constructors":[]}} 
//it inherits Class1 but Class1 does not have a constructor
```
[try this code](http://jsfiddle.net/7WHYJ/)

#### Passing custom params
```javascript
CC.def("Class1", function(opts) {
   console.log(JSON.stringify(opts));
    //will prompt all the options defined below
});


var element = CC.new("#Id1 Class1", {
    //passing some attributes to constructor
    x: 30,
    y: 40,
    w: 10,
    h: 5,
    otherParam: "can be used by the constructor of any class it inherits"
});
```
[try this code](http://jsfiddle.net/kyf54/)