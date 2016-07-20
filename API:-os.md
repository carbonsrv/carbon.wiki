# os extensions

Similar to the `io` library, the `os` library also lacks some important functions.

## `exists = os.exists(path)`
Checks if a file/directory at `path` exists, returning `true` if it does, otherwise `false`.

## `path = os.pwd()`
Returns the current directory.

## `os.chdir(path)`
Changes current directory to `path`.

## `absolute_path = os.abspath(path)`
Resolves the relative directory path `path` to an absolute one, returning that.

## `os.sleep(secs)`
Sleeps for `secs` seconds.