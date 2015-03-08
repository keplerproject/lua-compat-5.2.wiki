# Compat-5.2

Compatibility module providing Lua-5.2-style APIs for Lua 5.1.

Some of the functions provided by Compat-5.2 do not provide 100% compatibility with Lua 5.2 due to technical reasons. This page links to specific information about each affected function.

## Lua API

Differing error messages or even lines in stack traces are not listed as incompatibilities here.

*   [`collectgarbage`](collectgarbage)
*   [`ipairs`](ipairs)
*   [`pairs`](pairs)
*   [`debug.setuservalue`](debug.setuservalue)
*   [`debug.getuservalue`](debug.getuservalue)
*   [`os.execute`](os.execute)
*   [`package.searchpath`](package.searchpath)
*   [`io.lines`](io.lines)
*   [`io.read`](io.read)
*   [`file:lines`](file.lines)
*   [`file:read`](file.read)
*   [`pattern matching`](pattern_matching)

## C API

Most implemented functions use the Lua stack for temporary values (and may use more stack space than the original function), but they ensure that enough space is available by means of `luaL_checkstack`. Also, differing error messages are not explicitly listed as incompatibilities. Some functions are available for Lua 5.0, too, but there is no support, and missing functions are not listed here.

*  [`lua_getuservalue`](lua_getuservalue)
*  [`lua_setuservalue`](lua_setuservalue)
*  [`luaL_Buffer`](luaL_Buffer)
*  [`luaL_checkversion`](luaL_checkversion)
*  [`luaL_requiref`](luaL_requiref)
