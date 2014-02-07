### void CC.remove( Element el )

Removes the element of param, but first, triggers it's "remove" event.

```javascript
CC.def("Class1", function(){

    this.bind("remove", function(){
       //you can clear the object memory here
        console.log(this.id); //will prompt "#Id2"
    });

});

CC.new("#Id1 Class1");
var el2 = CC.new("#Id2 Class1");

CC.remove(el2);

console.log(CC("#Id2").length); //will prompt 0
```
[try this code](http://jsfiddle.net/v5cZ2/)