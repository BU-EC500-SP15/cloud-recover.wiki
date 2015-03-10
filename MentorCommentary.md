
## api/lib/core.js

Including all of the functions in a `module.exports` block
just adds a level of indent that is unnecessary and reduces
readability.
Instead use:

```
module.exports = {};

module.exports.openDBConnection = function (...) { ... }
module.exports.closeDBConnection = function (...) { ... }
```

This has the side effect of documenting that they are exported
functions, and eliminates the need for a comment telling you
what you can already tell from the code.

> Comments are good, but should not include obvious information.

The line `http.get(url, func...` should not inline the function.
The function has a name.  Define it and then pass the function
object as the argument.

```
function handleResponse(..) { ... }
http.get( url, handleResponse );
```

The same goes for:

```
response.pipe(bl(function(...
```

### Structure of DB connection

You suggested creating a reusable database connection function by
passing a callback for after the login.
Given that the connection can live than a single query, this
seems more like a case of a new object type.
Create a DBConnection object which contains a login/password
lookup and connection request.
Then provide a method on that object that executes a query
using the existing connection.

```
var db = new DBConnection();
var results = db.query( "..." );
```

The DBConnection object should contain everything needed to make
the request.  The consumer of the DBConnection object should not
know how/when the object makes a connection.

## api/routes/login.js

The style of continuing indented `if` statements does not scale well.
Eliminate error cases early and return, then when you get to the real
work you know all of the error cases have been handled.

```
if ( err ) {
    console.log( ... );
    return;
}
if ( result[0] == null ) {
    console.log( ... );
    return;
}
var hash = ...
if ( corelib.checkPasswordHash(...) == false ) {
    console.log( ... );
    return;
}
// Everything is OK - do the work
checkUserLoginStatus(...);

```

<!-- vim: set autoindent expandtab sw=4 syntax=markdown : -->
