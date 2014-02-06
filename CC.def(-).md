### void CC.def( String classesStr, Function constructor )
With a string param that represents the classes and a function param that represents the constructor, defines a class to be used for future instances and inheritances. The classesStr may have "OneClassName OrMore".

#### Defining a Class
```javascript
CC.def("SubjectClass", function(opts){

    //when we use "this." it is public
    //when we use "var " it is private
    
    this.publicAtr = "this is public";
    var privateAtr = "this is private ";
    
    if (opts) {
        this.publicAtrByConstructor = opts.param1;
        var privateAtrByConstructor = opts.param2;
    }
    
    var el = this; // to access public fields inside private methods
    
    var privateMethod = function(){
        return privateAtr;
    };
    
    this.publicMethod = function(){
        return privateMethod() + this.publicAtr;
    };
    
    var privateMethodAcessingConstructorParams = function(){
        return el.publicAtrByConstructor;
    };
    
    this.publicMethodAcessingConstructorParams = function(){
        return privateMethodAcessingConstructorParams() + privateAtrByConstructor;
    };
    
});


var elId2 = CC.new("#Id2 SubjectClass", {
    param1: "foo",
    param2: "bar"
});

console.log(elId2.publicAtrByConstructor); //will prompt "foo"
console.log(elId2.publicMethodAcessingConstructorParams()); //will prompt "foobar"
```
[try this code](http://jsfiddle.net/PgV5j/)

#### Defining multiple constructors
```javascript
CC.def("SubjectClass", function(){

    this.atr1 = 1;
    this.atr3 = 3;
    
});

CC.def("SubjectClass", function(){

    this.atr2 = 2;
    this.atr3 = 4;
    
});


var elId2 = CC.new("#Id2 SubjectClass");

console.log(elId2.atr1); //will prompt 1
console.log(elId2.atr2); //will prompt 2
console.log(elId2.atr3); //will prompt 4
```
[try this code](http://jsfiddle.net/D6QDP/)