### void loop()
Makes the animation start from beginning and loop itself forever until pause is called

```javascript

var x;

var animation = new CC.Animation(function(){
    x++;
    console.log(x);
}, 80);

animation.beforeStart(function(){
   x = 0;
});

CC.startLoop();
animation.loop();

```
[Try this code](http://jsfiddle.net/42zxposs/)