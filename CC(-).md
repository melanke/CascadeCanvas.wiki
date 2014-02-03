### ElementList CC( String selector )
With a string param that represents a selector, returns an [[Element List]].
The selector may be "#TheElementId" or "ClassNames Separated BySpace".

#### By Classname
```javascript
//populating some elements to select
CC.new("Class1");
CC.new("Class1 Class2");
CC.new("#Id1");
CC.new("#Id2 Class2");
CC.new("#Id3 Class3");

var selectionOfClass1 = CC("Class1");
console.log(selectionOfClass1.length); //will prompt 2 (remember: this is not an array)

console.log(CC("Class1 Class2").length); //will prompt 1
```
[try this code](http://jsfiddle.net/7M6hP/1/)

#### By Id
```javascript
//populating some elements to select
CC.new("Class1");
CC.new("Class1 Class2");
CC.new("#Id1");
CC.new("#Id2 Class2");
CC.new("#Id3 Class3");

var elementId2 = CC("#Id2").e(0); 
//we commonly use the 'e' method of ElementList
//to select the element in the position
//this way we can use properties and methods of the element
console.log(elementId2.id); //will prompt "#Id2"

console.log(CC("#Id3 Class3").length); //will prompt 1
console.log(CC("#Id3 Class2").length); //will prompt 0
```
[try this code](http://jsfiddle.net/xj4DQ/1/)