### `luaL_checkversion`

The Lua 5.2 function `luaL_checkversion` makes sure that there is only
one Lua library linked to an extension module, and that this library
has the same version that was used during compilation of the extension
module.
The compatiblity implementation is empty, so it doesn't do either of
those checks. It simply makes your code compile if you use this
function in your extension module code.
