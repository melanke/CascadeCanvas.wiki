### CC.Promise CC.loadResources( String[] imgUrls )
Loads the images asynchronously by url and returns a [[CC.Promise]] to let you know when it is completed.

#### Loading two images
```javascript
var url1 = "https://avatars3.githubusercontent.com/u/4949807?s=200";
var url2 = "https://avatars1.githubusercontent.com/u/1337983?s=200";

CC.loadResources([url1, url2]).then(function(){
    var image1 = CC.useResource(url1);
    document.body.appendChild(image1);
    
    var image2 = CC.useResource(url2);
    document.body.appendChild(image2);
});
```
[Try this code](http://jsfiddle.net/4wg9J/)