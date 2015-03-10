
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

<!-- vim: set autoindent expandtab sw=4 syntax=markdown : -->
