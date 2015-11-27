# Creating and managing Routes

Routes are what makes up your app. Without routes, the webserver will do nothing but 404.

The path is a pattern, but not a lua pattern.

You can put `/whatever` in and it'll only match that.

You can also put in wildcards and variables to do more dynamic things.

Wildcards: `/*wildcardname`

Variables: `/:variablename`

The results get stored in the parameters of the request.
## `srv.GET/POST/PUT/DELETE/PATCH/HEAD/OPTIONS(path, handler)`

Each of these functions sets up a route fitting their respective http verb.

`path` is the routes path, `/`, `/myroute` and similar.

# Handlers

Handlers are the things that do the work in your routes.

## `mw.echo(data, resp)`

Just sends the `data` to the client, pretty much the simplest you can think of.

It is set to output HTML, if you want to output raw text instead, use the method below.

## `mw.echoText(data, resp)`

Same as above, but instead of sending the `data` as HTML, it sends it as raw text.

## `mw.static(path[, prefix])`

This is a function to host files out of the web root.

Path is a relative path in the web root, prefix is the thing that gets stripped away from it.
If you put a route at `/test` but want to serve the contents of `/`, you set prefix to `"/test"`. Normally not super useful.

You don't have to provide prefix, it is automatically `""` then.

## `mw.new(functions[, bindings, instances])`

This is the most versatile route/middleware: Dynamic Lua routes!

Basically, you pass a function to it that will run on each hit of the route.

With a few functions, you can get the requests' data, like the parameters from the request, but you can also send data back, obviously.

There will be a lengthier wiki page about it with more detail, but below is the tl;dr:

### Request information

Parameters: `param(paramname)`

Post Variables: `form(postvarname)`

Query Parameters: `query(queryvarname)`

Headers: `header(headername)`

### Returning Data

Setting headers: `header(headername, value)`

Returning Content: `content(data, responsecode, contenttype)`