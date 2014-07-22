### Object[] CC.sort( Object[] arrayToBeSorted, String[] propertyAndOrder1 [, String[] propertyAndOrderN ] )
Sorts the objects of an array by an attribute of the objects and the order to be sorted.

####Sorting by number Ascending
```javascript
var entry = [{
    b: 8
},{
    a: 3,
    b: 9
},{
    a: 7,
    b: 3
},{
    a: 9,
    b: 2
},{
    a: -2,
    b: 9
},{
    a: 3,
    b: 1
}];

var result = CC.sort(entry, ["a", "ASC"]);
var expected = [{
    a: -2,
    b: 9
},{
    b: 8 //if it doesn't have the attribute, we consider it 0 (zero)
},{
    a: 3,
    b: 9
},{
    a: 3,
    b: 1
},{
    a: 7,
    b: 3
},{
    a: 9,
    b: 2
}];

//the result is right
console.log(result);
console.log(expected);
```
[Try this code](http://jsfiddle.net/zgLuQ/1/)

####Descending
```javascript
var entry = [{
    a: 5,
    b: 8
},{
    a: 3,
    b: 9
},{
    a: 7,
    b: 3
},{
    a: 9,
    b: 2
},{
    a: 6,
    b: 9
},{
    a: 3,
    b: 1
}];

var result = CC.sort(entry, ["a","DESC"]);
var expected = [{
    a: 9,
    b: 2
},{
    a: 7,
    b: 3
},{
    a: 6,
    b: 9
},{
    a: 5,
    b: 8
},{
    a: 3,
    b: 9
},{
    a: 3,
    b: 1
}];

//the result is right
console.log(result);
console.log(expected);
```
[Try this code](http://jsfiddle.net/Z9yqn/1/)

####Sorts by string
```javascript
var entry = [{
    a: "bacalhau",
    b: 8
},{
    a: "abacaxi",
    b: 9
},{
    a: "carambola",
    b: 3
},{
    a: "zebra",
    b: 2
},{
    a: "damasco",
    b: 9
},{
    a: "carambola",
    b: 1
}];

var result = CC.sort(entry, ["a" "ASC"]);
var expected = [{
    a: "abacaxi",
    b: 9
},{
    a: "bacalhau",
    b: 8
},{
    a: "carambola",
    b: 3
},{
    a: "carambola",
    b: 1
},{
    a: "damasco",
    b: 9
},{
    a: "zebra",
    b: 2
}];

//the result is right
console.log(result);
console.log(expected);
```
[Try this code](http://jsfiddle.net/R4uhN/1/)

####Sorts by date
```javascript
var entry = [{
    a: new Date(2013, 9, 29),
    b: 8
},{
    a: new Date(2008, 11, 30),
    b: 9
},{
    a: new Date(2010, 5, 12),
    b: 3
},{
    a: new Date(2009, 9, 11),
    b: 2
},{
    a: new Date(2014, 1, 1),
    b: 9
},{
    a: new Date(2010, 5, 11),
    b: 1
}];

var result = CC.sort(entry, ["a", "ASC"]);
var expected = [{
    a: new Date(2008, 11, 30),
    b: 9
},{
    a: new Date(2009, 9, 11),
    b: 2
},{
    a: new Date(2010, 5, 11),
    b: 1
},{
    a: new Date(2010, 5, 12),
    b: 3
},{
    a: new Date(2013, 9, 29),
    b: 8
},{
    a: new Date(2014, 1, 1),
    b: 9
}];

//the result is right
console.log(result);
console.log(expected);
```
[Try this code](http://jsfiddle.net/9GjUd/1/)

#### Sorting by function result
```javascript
var entry = [{
    b: 8
},{
    a: function(){ return 3; },
    b: 9
},{
    a: function(){ return 7; },
    b: 3
},{
    a: function(){ return 9; },
    b: 2
},{
    a: function(){ return -2; },
    b: 9
},{
    a: function(){ return 3; },
    b: 1
}];

var result = CC.sort(entry, ["a", "ASC"]);
var expected = [{
    a: function(){ return -2; },
    b: 9
},{
    b: 8 //if it doesn't have the attribute, we consider it 0 (zero)
},{
    a: function(){ return 3; },
    b: 9
},{
    a: function(){ return 3; },
    b: 1
},{
    a: function(){ return 7; },
    b: 3
},{
    a: function(){ return 9; },
    b: 2
}];

//the result is right
console.log(result);
console.log(expected);
```
[Try this code](http://jsfiddle.net/zgLuQ/2/)



#### Sorting with multiple properties
```javascript
var entry = [{
    b: 8
},{
    a: 3,
    b: 7
},{
    a: 3,
    b: 9
},{
    a: 7,
    b: 3
},{
    a: 9,
    b: 2
},{
    a: -2,
    b: 9
},{
    a: 3,
    b: 1
}];

var result = CC.sort(entry, ["a", "ASC"], ["b", "DESC"]);
var expected = [{
    a: -2,
    b: 9
},{
    b: 8
},{
    a: 3,
    b: 9
},{
    a: 3,
    b: 7
},{
    a: 3,
    b: 1
},{
    a: 7,
    b: 3
},{
    a: 9,
    b: 2
}];

//the result is right
console.log(result);
console.log(expected);
```
[Try this code](http://jsfiddle.net/4hAq5/)

### Object[] CC.sort( Object objectToBeSorted, String attributeName )
Sorts the attributes of objectToBeSorted by an attribute inside of it's attributes and returns an array as result. It is hard to explain with words, check the examples.

####A Simple Example
check the array example for more, they works exactly the same
```javascript
var entry = {
    these: {
        a: 5,
        b: 8
    },
    
    names: {
        a: 3,
        b: 9
    },
    
    doesnt: {
        a: 7,
        b: 3
    },
    
    matter: {
        a: 9,
        b: 2
    },
    
    bla: {
        a: 6,
        b: 9
    },
    
    ble: {
        a: 3,
        b: 1
    }
};

var result = CC.sort(entry, ["a", "ASC"]);
var expected = [{
    a: 3,
    b: 9
},{
    a: 3,
    b: 1
},{
    a: 5,
    b: 8
},{
    a: 6,
    b: 9
},{
    a: 7,
    b: 3
},{
    a: 9,
    b: 2
}];

//the result is right
console.log(result);
console.log(expected);
```
[Try this code](http://jsfiddle.net/53pFZ/1/)