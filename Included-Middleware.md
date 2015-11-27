# Included Middleware

Carbon includes some middleware for you to use.

To activate a middleware, run `srv.Use(middleware_initializer())`.

## `mw.Logger()`

`mw.Logger` is the logger you see everywhere.

It is activated by default, so no need to `srv.Use()` it.

## `mw.Recovery()`

`mw.Recovery` prevents Carbon from going down by a crashing handler.

It is recommended to not use this in production software, as it slows down things a little bit and bugs are going by mostly undetected, instead, use proper error handeling in your application.

## `mw.GZip()`

This middleware applies GZip compression to every route, not much more to say here.