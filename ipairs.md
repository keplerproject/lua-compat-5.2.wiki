### `ipairs`

The `ipairs` function in Lua 5.2 respects a metamethod `__ipairs`. The
compatibility implementation does the same, but since it is
implemented in Lua in relies on `debug.getmetatable` (if available) or
`getmetatable` to check for that metamethod. If `debug.getmetatable`
is not available, this might not work for metatables containing a
`__metatable` field. See also [`pairs`](pairs).
