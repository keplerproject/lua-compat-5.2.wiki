### `package.searchpath`

The native implementation of `package.searchpath` in Lua 5.2 uses
various preprocessor macros to configure the specific symbols used for
the path templates in `package.path`/`package.cpath`. The
compatibility implementation is written in pure Lua and has no access
to the preprocessor macros, so it uses the default values (`;` as the
path separator, `?` as place holder for the module name).

