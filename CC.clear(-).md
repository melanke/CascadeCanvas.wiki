### void CC.clear( )
Removes all classes, elements and events, it clears everything stored at CascadeCanvas.

#### Example
```javascript
CC.def("Class1", function(){});
CC.new("#Id1 Class1");
CC.bind("Event1", function(){});

CC.clear();
//will remove all defined above
```
[try this code](http://jsfiddle.net/LFLeA/)