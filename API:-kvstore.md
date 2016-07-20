# kvstore

A simple thread safe memory backed temporary key-value store for all your needs.

## `kvstore.set(name, value)`
Sets the entry `name` to `value`.

## `value = kvstore.get(name)`
Returns the set entry `name` or `nil`.

## `kvstore.del(name)`
Deletes the entry named `name`, pretty much the same effect as setting it `nil`.

## `kvstore.inc(name[, amount])`
Increases a number previously set with `kvstore.set` by one, or amount if given.

## `kvstore.dec(name[, amount])`
Does the same as above, but decreasing the number instead of increasing it.