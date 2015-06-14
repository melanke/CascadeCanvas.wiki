Maybe one of the best things of CascadeCanvas is the way the Drawer works, the [[Element]] is drawn in a declarative way, you don't have to tell how you want to draw, only what you want to draw, much easier to use and reuse code.

### CC.screens

CascadeCanvas works with multiple screens, each screen render the stage from a point of view depending on its position.
If you have a canvas with the id "CascadeCanvas" it will configure automatically like below:

```javascript
CC.screens = [{
    htmlId: "CascadeCanvas",
    context: canvas.getContext("2d"),
    x: 0,
    y: 0,
    w: canvas.offsetWidth,
    h: canvas.offsetHeight,
    setCenter: setCenter
}];
```
To apply this changes you need to call [[CC.startLoop( )]] or [[CC.loadScreens( )]].

If you want to configure the screen you can use the properties defined above, only the htmlId is mandatory, which is the id of the canvas DOM element you want to render.

### CC.step

The step is a counter of drawings, each time CC draws the elements the step will increase by 1. It is used to help with animations.
### CC.tiles

This is where you should define the tiles of the game to use as pieces of the layer, You can check "[[Defining Element's layers]]" section to know how to use the tiles and [[CC.loadResources( )]] to know how to load images before declaring them on the tile
```javascript
CC.tiles = {
    "name of the tile": {
        url: "path/to/resource/loaded/before.png",
        x: 160, //x position of the sprite in the image
        y: 48, //y position of the sprite in the image
        frames: 5, //how many frames of the animation,
        delay: 10 //how many loops until the next frame
    }
};
```
### [[CC.draw( )]]

Draws everything, called at each gameloop, only useful if the gameloop is stopped.

### [[CC.loadScreens( )]]

Configures the screens, it is called at the [[CC.startLoop( )]], only useful if you configured the screens after the game loop or if you don't want a game loop.

### [[CC.transformLayer( )]]

Makes a transition between 2 layers, making a halfway based on the percentage

### [[Defining Element's layers]]

Learn how to define how your elements will be drawn