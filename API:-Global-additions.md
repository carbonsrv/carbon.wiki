# Global additions

# String formatting using %

This allows one to format a string using %.

Example:
```lua
print("Hello, %s!" % "world")
-- is the same as
print(string.format("Hello, %s!", "world"))

print("How are you %s, %s?" % {"today", "my friend"})
-- is the same as
print(string.format("How are you %s, %s?", "today", "my friend"))
```

# `unixtime()`
Returns the current unix time stamp.

# `syntaxhl(code[, customcss])`
Highlights `code` using a syntax agnostic highlighter, namely [syntaxhighlight](https://github.com/sourcegraph/syntaxhighlight), returning HTML.

`customcss`
 is optionally a [code-prettify](https://github.com/google/code-prettify) compatible theme.