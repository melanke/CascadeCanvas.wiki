An Element is an object of your game/application model, your main character, an enemy, the background, everything inherits from Element even if you don't write any class. Element have many methods to manipulate itself.

### el.classes
The classes the element inherit, each class with the constructors defined before with [[CC.def( )]]
```
{
    Class1: {
        constructors: [
            function() {},
            function() {}
        ]
    },
    Class2: {
        constructors: [
            function() {}
        ]
    }
}
```
### el.layers
The layers of the element, a description of how the element will be drawn. Read more about how to declare your layers in the [[Drawer]] section.
```
{
    layerName: {
        fill: { color: "red" }
    }
}
```

### el.id
The unique id of the element, useful to search for it using [[CC( )]]

### el.x
The X position of the element

### el.y
The Y position of the element

### el.w
The width of the element

### el.h
The height of the element

### el.angle
The rotation angle of the element

### el.anchor
The anchor point of the element
```
{
    x: 123,
    y: 231
}
```

### el.flip
If the element is flipped horizontally, vertically or both. Possible values: null, "x", "y" or "xy"

### el.hidden
If the element is hidden and will not be drawn

### el.zIndex
The Z position of the element, in what order it will be drawn, a element with less zIndex will be drawn in front of the other.

### el.fixedOnScreen
A boolean that if false the position of the element is based on [CC.screens](Drawer#wiki-ccscreens) position, and will be drawn naturally and be hidden if the screen is far from it. If true the elements position is based on position 0x0 and will be always fixed

### Event "remove"
An event triggered when the element is removed, a good chance to clear the memory used by the class

### Event "removeClass.{classname}"
An event triggered when the class is removed from the element, if the class named "Class1" is removed the namespace of the element will be "Class1" and can be binded like this:
```javascript
this.bind("removeClass.Class1", function(){ });
```

### [[el.inherit( )]]
### [[el.matches( )]]
### [[el.merge( )]]
### [[el.remove( )]]
### [[el.removeClass( )]]
### [[el.became( )]]
### [[el.while( )]]
### [[el.onClick( )]]
### [[el.hideAllLayers( )]]
### [[el.toggleLayers( )]]
### [[el.bind( )]]
### [[el.unbind( )]]
### [[el.trigger( )]]
### [[el.clearEvents( )]]