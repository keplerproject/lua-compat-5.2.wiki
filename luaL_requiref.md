### `luaL_requiref`

The [Lua manual][1] states that `luaL_requiref` sets
`package.loaded[modname]`. This is also what the compatibility
implementation does. The original function in Lua 5.2 sets
`_LOADED[modname]` in the registry instead. `package.loaded` and
`_LOADED` in the registry usually are the same table unless you
changed that.

  [1]:  http://www.lua.org/manual/5.2/manual.html#luaL_requiref
