### CC.Promise CC.ajax( String method, String url [, Object data] [, Object headers] )
Make an AJAX request with the specified http method that can be 'GET', 'POST', 'PUT' or 'DELETE', the URL of the Webservice, and optional parameters and headers.

#### Making a get request to /r/javascript
```javascript
CC.ajax("GET",
        "http://www.reddit.com/r/javascript.json")
.then(function(success, responseText, xhr){
    
    var posts = JSON.parse(responseText);
    console.log(posts);
    
});
```
[Try this code](http://jsfiddle.net/jWv5f/)

#### Using parameters
```javascript
CC.ajax("GET", "http://www.reddit.com/r/javascript/top.json",
{
    t: "all"        
}).then(function(success, responseText, xhr){
    
    var posts = JSON.parse(responseText);
    console.log(posts);
    
});
```
[Try this code](http://jsfiddle.net/KZ9qU/)

#### POST request with parameter
```javascript
CC.ajax("POST", "http://ucommbieber.unl.edu/CORS/cors.php",
{ 
    name: "CascadeCanvas" 
}).then(function(success, responseText, xhr){
    
    console.log(responseText);
    
});
```
[Try this code](http://jsfiddle.net/54zNV/)

