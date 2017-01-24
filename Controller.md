#Controller
##Importing
```javascript
const Controller = require("qwert/Controller");
```

##Usage
```javascript
module.exports = Controller(fn, options);
```
see [fn(#fn) and [options](#options)

##Arguments
###Fn - controller function
Controller function example:
```javascript
function fn(params...) {
    // Controller logic
}
```
params are [services](#)