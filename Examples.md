# Examples

Here are a few examples to get you started with Carbon, showing you how you can do basic tasks.

For more advanced things, check the wiki out, but don't worry if there is no page on the topic you look for: Take a look at the "Known Issues" issue.

## Basic "Hello world!"

``` lua
srv.GET("/", mw.echo(doctype()( -- Write a static html site out.
  tag"body"(
    tag"h1"("Hello world!")
  )
))))

print("Good to go!") -- Output a message to prove we are done.
```

## Basic Pastebin Server

Take a look at [CPaste](http://github.com/carbonsrv/cpaste).
A running CPaste instance is located at <http://phosphor.i0i0.me>.

## Basic Blog

Take a look at [CBlargh](http://github.com/carbonsrv/cblargh).
vifino runs his blog at <http://blog.phosphor.i0i0.me> - Powered by CBlargh and the "RETROBLAST" theme.