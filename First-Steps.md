## Setup

### HTML5 Canvas
CascadeCanvas works with HTML5 Canvas. The easiest way to use the canvas with CC is setting the id of the tag "CascadeCanvas"
```html
<canvas id="CascadeCanvas" width="800" height="600"></canvas>
```
If you want to use another id, multiple canvas, or if you already have a canvas context, you should read [CC.screens](Drawer#wiki-ccscreens) for more options

### Script tag
Add the script tag in your html
```html
<script src="cc.js" type="text/javascript"></script>
```
Make a [download](https://rawgithub.com/CascadeCanvas/CascadeCanvas/master/cc.min.js) if you haven't yet

### Using with Require.js
```javascript
require(["cc.js"], function(CC){

});
```
### Install via Bower
```
bower install CascadeCanvas
```

## [[Creating your first game]]
The best way to learn is putting your hands-on, lets develop a simple game