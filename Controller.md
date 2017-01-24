#Controller
##Importing
```javascript
const Controller = require("qwert/Controller");
```

##Usage
```javascript
module.exports = Controller(fn, options);
```
see [fn](#fn) and [options](#options)

##Arguments

###Fn - controller function
Controller function example:
```javascript
function fn(args...) {
    // Controller logic
}
```
*args* are [services](#) you can use as many service as you needed, no matter ordering, only argument name matters

###Options - controller options object
example:
```javascript
var options = {
    route: "/",
    middleware: "middleware"
};
```
- *route* - String, Controller will be executed on this route
- *middleware* - String or Array of strings, middleware for this route

##Example
```javascript
const Controller = require("qwert/Controller");

module.exports = Controller(function($get, $response){
    $response.send("Hello, "+$get.get("name"));
}, {
    route: "/test",
    middleware: "someMiddleware"
})
```