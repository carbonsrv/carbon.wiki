# sql
A library for database support

Currently mysql, sqlite3 and postgres are supported

## `sql.drivers()`
Returns a table containing all drivers available, currently: `{"mysql","sqlite3","postgres","yql","ql","ql-mem"}`

## `sql.open(drivername, dsn)`
Returns a new sql_database object, driver name has to be one returned from `sql.drivers()`
### Example for a sqlite3 database in memory:
```lua
local db = sql.open("sqlite3",":memory:")
```

The `dsn` string, SQL syntax and more depends on the driver:
* `mysql`
  - MySQL Syntax.
  - DSN: https://github.com/go-sql-driver/mysql#dsn-data-source-name
* `postgres`
  - Postgres Syntax.
  - DSN: https://godoc.org/github.com/lib/pq#hdr-Connection_String_Parameters
* `sqlite3`
  - SQLite3 Syntax.
  - DSN: https://godoc.org/github.com/mattn/go-sqlite3#SQLiteDriver.Open
* `yql`
  - YQL: Yahoo Query Language
  - DSN: 
    * `""`
      - Defaults to `""`, public queries.
    * `"consumerkey|consumersecret"`
      - Private API query
    * `"consumerkey|consumersecret|env"``
      - Private API query with env
  - https://github.com/mattn/go-yql
* `ql`/`ql-mem`
  - Simple database purely in Go.
  - https://godoc.org/github.com/cznic/ql

## `sql_database:exec(statement, ...)`
Executes a sql statement, `$1`, `$2` etc. are replaced by the extra arguments passed to it
### Example
```lua
db:exec("CREATE TABLE users (name text, age int)") -- Create a new table called users with the rows name and age
db:exec("CREATE TABLE admins (name text, age int)") -- Same as above for admins
db:exec("INSERT INTO users (name, age) VALUES ($1, $2)", "bauen1", 15)
db:exec("INSERT INTO users (name, age) VALUES ($1, $2)", "bob", 21)
db:exec("INSERT INTO admins (name, age) VALUES ($1, $2)", "vifino", 16)
```

## `sql_database:query(statement, ...)`
Executes a sql statement and returns the results if successful else returns nil and a error message
It also accepts extra arguments like `sql_database:exec(statement, ...)`
Surround with `assert()` to see the error messages
### Example
```lua
local rows = assert(db:query("SELECT * FROM users"))
for i=1, rows.n do
  print("Showing row number " .. tostring(i))
  for k,v in pairs(rows[i]) do
    print("> " .. tostring(k), tostring(v))
  end
end
```

## `sql_database:prepare(statement)`
Just like `sql_database:query(statement, ...)` but you prepare a statement beforehand and then execute it repeatedly


### Example
```lua
local min_ages = {8, 18}
local statement = db:prepare("SELECT * FROM users WHERE age>=$1")
for _,min_age in pairs(min_ages) do
  print("Users with a minimum age of " .. tostring(min_age))
  local rows = statement:query(min_age)
  for i=1, rows.n do
    print("Showing row number " .. tostring(i))
    for k,v in pairs(rows[i]) do
      print("> " .. tostring(k), tostring(v))
    end
  end
end
```

## `sql_database:close()`
Closes a database object

## `sql.con`
Don't mess with this unless you know what your doing