This page describes the main structure of CascadeCanvas: Classes, Elements and Element Lists, how to create them and how to find them.

An [[Element]] is an object of your game/application model, your main character, an enemy, the background, everything inherits from Element even if you don't write any class. Element have many methods to manipulate itself. When you instantiate an Element it is registered in a map of elements used by CC to manage the stage.

If you don't know Object Oriented Programming yet, when you need to describe a behavior that will be reused, you can describe it in a class and instantiate many objects of this class and have its behavior. When we say a class inherits from another we mean a class is based on another like the code of the super class is defined in the subclass.

CascadeCanvas works with Multi-inheritance, that means you can have a single object with many classes, and a class that inherits many classes. Every class defined will be usable only after its definition.

After instantiating an element you can select it by the id or the classes it inherits, and after selecting them you can perform many operations with this [[Element List]].

### [[CC( )]]
Select an Element List by #id, class names or * for all

### [[CC.new( )]]
Instantiate a new Element and put it in the stage

### [[CC.def( )]]
Define a class

### [[CC.clear( )]]
Removes all classes, elements and events, it clears everything

### [[CC.remove( )]]
Remove a single Element

### [[CC.areaSearch( )]]
Search for elements inside de area specified

### [[CC.level( )]]
Instantiate a lot of elements at once

### CC.classes
A map of the classes already defined (name, constructors). It follows this structure:
```javascript
{
    className1: {
        constructors: [
            function(){}, 
            function(){}
        ]
    },
    className2: {
        constructors: [
            function(){}
        ]
    }
}
```
You should not change it, but you may look at it:
```javascript
CC.def("Dog", function(opt) {
    this.name = opt.name;
});

console.log("Dog? " + (CC.classes.Dog != null)); 
//yes, we have a Dog class

console.log("Cat? " + (CC.classes.Cat != null)); 
//nope
```
[Try this code](http://jsfiddle.net/7h6o3z7p/)