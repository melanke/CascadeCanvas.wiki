### ElementList CC( String selector )
returns an [[Element List]] of elements that match the string passed as argument
use selector '*' to select all, '#elementId' to select the element by id 'elementId', 
'Class1 Class2' to select elements that contain both classes 'Class1' and 'Class2'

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