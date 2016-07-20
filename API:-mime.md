# MIME

Queries the MIME database.

## `mimetype = mime.byext(ext)`
Returns the correct mime type for a file with the extension `ext`.

Example:
```lua
print(mime.byext(".txt")) -- prints "text/plain; charset=utf-8"
```

## `ext = mime.bytype(type)`
The opposite of `mime.byext`.

Example:
```lua
local prettify = require("prettify")
print(prettify(mime.bytype("text/plain; charset=utf-8")))
-- Prints this:
--[
{
  1: .asc
  2: .brf
  3: .conf
  4: .def
  5: .diff
  6: .in
  7: .list
  8: .log
  9: .pot
  10: .srt
  11: .text
  12: .txt
}
--]
```