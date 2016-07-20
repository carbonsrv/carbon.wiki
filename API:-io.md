# io extensions

There are a couple functions lacking in Lua in terms of I/O.

Below are functions which hopefully fill that lack.

## `list, error = io.list(dir)`
Returns a list of files and directories in a directory as a numerated table.

If listing fails, it returns `nil` as its first return value, with the second one being the error (`assert` compatible).

## `matches = io.glob(pattern)`
Globs through the filesystem, returning all files matching `pattern`.
`pattern` can be something along the lines of `/usr/*/bin/carbon`.

## `timestamp = io.modtime(path)`
Returns the timestamp of the last modification date of `path`.

## `isdir = io.isDir(path)`
Checks if `path` is a directory or not, returning `true` if it is, `false` otherwise.

## `size = io.size(file)`
Returns the file size of `file` in bytes.