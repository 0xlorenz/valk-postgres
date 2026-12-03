# valk-postgres

A package to query PostgreSQL databases. The package is purely written in Valk and has no OS-package dependencies.

Requires Valk 0.10.0 or newer.

API documentation: [docs/api.md](docs/api.md), [docs/api-full.md](docs/api-full.md).

## Install

```
vman install github.com/0xlorenz/valk-postgres
```

## Example

```rust
// Init (or use connect_url / connect_options / connect_unix / connect_with)
let db = postgres.connect("127.0.0.1", "user", "password", "dbname", 5432) ! panic("Failed to connect: %{E.message}")
defer db.close()

// Run query + parameters (exec discards rows and returns affected_rows)
let changed = db.exec("UPDATE users SET name = :name WHERE id = :id", .{ "name" => "test", "id" => 1 }) ! panic("Error: %{E.message}")

// Bind early
db.bind("name", "test")
db.query("UPDATE users SET name = :name WHERE id = :id", .{ "id" => 1 }) ! panic("Error: %{E.message}")

// Nameless parameters
db.bindv("test")
db.bindv(10)
db.query("UPDATE users SET name = ? WHERE id = ?") ! panic("Error: %{E.message}")

// Select
db.query("SELECT * FROM users WHERE id > :id", .{ "id" => 10 }) ! panic("Error: %{E.message}")

// Fetch 1-by-1
let user : Map[postgres.Value] = .{}
while db.fetch_row(user) ! panic("Error: %{E.message}") {
    println("name: " + (user["name"] ?? "/"))
}

// Fetch all
let users = db.fetch_all() ! panic("Error: %{E.message}")

// Fetch one
db.query("INSERT INTO users (name) VALUES (:name) RETURNING id", .{ "name" => "new" }) ! panic("Error: %{E.message}")
let row = db.fetch_one() ! panic("Error: %{E.message}")

// Fetch without allocations: values are read straight from the receive buffer
db.query("SELECT id, name, avatar FROM users") ! panic("Error: %{E.message}")
let buf = ByteBuffer.new()
while db.next_row() ! panic("Error: %{E.message}") {
    let id = db.col_int(0)
    buf.clear()
    db.col_write(1, buf)
    let raw_avatar = db.col_bytes(2)
}
```

## Connecting & Configuration

- **Simple**: `connect(host, user, password, db, port, ssl)` and `connect_unix(socket_path, user, password, db, port)`.
- **URL**: `connect_url("postgres://user:pass@host:5432/dbname?sslmode=verify-ca&application_name=app")` (or `parse_url` to inspect `ConnectOptions` without dialing). Supports `postgres://`/`postgresql://`, percent-encoding, IPv6 `[::1]`, Unix sockets via `?host=/var/run/postgresql`, `sslmode` (`disable`, `prefer`, `require`, `verify-ca`, `verify-full`), `sslrootcert`, `sslcert`, `sslkey`, `sslpassword`, `channel_binding` (`disable`, `prefer`, `require`), `connect_timeout`, `connect_timeout_ms`, `application_name`, `statement_cache_size`, `max_message_size`, and `options`.
- **Full options**: `connect_options(postgres.ConnectOptions { ... })` configures timeouts (`connect_timeout_ms`, `read_timeout_ms`, `write_timeout_ms`), custom startup parameters (`Map[String]` such as `search_path`, `statement_timeout`, `TimeZone`), `application_name`, `statement_cache_size`, `max_message_size` (default 64 MiB), `channel_binding`, `on_notice` callback, and `SslOptions` (including `ca_file`, client certificates, encrypted keys, and `server_name` SNI override).
- **Authentication**: trust, cleartext password, MD5, SCRAM-SHA-256, and `SCRAM-SHA-256-PLUS` TLS channel binding (`tls-server-end-point`).
- **Unix domain sockets**: pass a socket directory (such as `"/var/run/postgresql"`, which resolves to `.s.PGSQL.<port>`), a socket file path, or a Linux abstract socket starting with `@` as `host`, or call `connect_unix`. `SslMode.prefer` skips SSL over Unix sockets.
- **Runtime controls**: `db.set_timeouts(read_ms, write_ms)`, `db.ping()`, `db.clear_statement_cache()`, and `db.statement_cache_size = 0` (uses unnamed statements for PgBouncer transaction pooling).

## Notes on Parameters & Types

- `:name` and `?` become `$1`, `$2`, ... and the values are sent separately. Add a cast where the server cannot infer the type: `SELECT :value::int`.
- An array bound to `:name` expands into a list: `WHERE id IN (:ids)` (empty arrays expand safely to `NULL`).
- Reading PostgreSQL arrays: call `value.to_array()` or `postgres.parse_pg_array(text)` / `parse_pg_array_bytes(bytes)` (with `max_depth` limit, default 64).
- First-class `bytea`: bind raw binary bytes with `postgres.Value.bytes(data)` or `.arg_bytes(data)` without hex expansion; read raw bytes with `value.to_bytes()`, `col_bytes(i)`, or `col_bytes_into(i, out)`.
- Binary result decoding is automatic for cached/prepared queries on `int2`, `int4`, `int8`, `oid`, `float8` (including `NaN`/`Infinity`/`-Infinity`), `bool`, `bytea`, `uuid`, `date`, `timestamp`, and UTC `timestamptz`.
- `col_write(i, buf)` and `col_write_into(i, writer)` format both text and binary columns directly into a `ByteBuffer` or `io.Writer` without intermediate strings.
- `affected_rows` holds the row count of the last command. Use `RETURNING` for generated ids.
- Server errors carry the SQLSTATE in `E.sqlstate`, plus `severity`, `detail`, and `hint`.

## Transactions & Cancellation

```rust
// Automatic commit on return, rollback on error
db.transaction(fn(tx: postgres.Connection) !postgres.Error {
    tx.exec("UPDATE accounts SET balance = balance - :amt WHERE id = 1", .{ "amt" => 50 }) !>
    tx.savepoint("credit") !>
    tx.exec("UPDATE accounts SET balance = balance + :amt WHERE id = 2", .{ "amt" => 50 }) !>
    tx.release_savepoint("credit") !>
}) ! panic("Error: %{E.message}")

// Explicit isolation / read-only / deferrable
db.begin_with(postgres.IsolationLevel.serializable, true, true) ! panic("%{E.message}")
db.commit() ! panic("%{E.message}")

// Cancel a long-running query from another coroutine (SQLSTATE 57014)
let token = db.cancel_token() ! panic("%{E.message}")
co fn(t: postgres.CancelToken) { t.cancel() _ }(token)
```

## Prepared statements

`prepare` parses and plans a statement on the server once; running it then only sends the values.
Use named maps (`query` / `run`) for ergonomics, or positional `start().arg(...).query()` / `.run()` for zero-map hot paths:

```rust
let find = db.prepare("SELECT id, name FROM users WHERE age > :age") ! panic("%{E.message}")
defer find.close()

// Ergonomic named binding
find.query(.{ "age" => 18 }) ! panic("%{E.message}")
let users = db.fetch_all() ! panic("%{E.message}")

// Zero-map positional binding (supports .arg(...) and .arg_bytes(...))
let insert = db.prepare("INSERT INTO users (name, avatar) VALUES (:name, :avatar)") ! panic("%{E.message}")
let changed = insert.start().arg("Ada").arg_bytes(raw_png).run() ! panic("%{E.message}")
```

A name used twice is one parameter, and every name needs a value. An array is sent as a Postgres
array, so a list of ids goes in as `WHERE id = ANY(:ids)`. `close` releases the statement on the
server; closing the connection releases them all.

## Pipelining & PipelinePool

A `Pipeline` lets the coroutines of one thread share a connection: their prepared queries go out
together and the results come back in order, without a round trip per query. Each query is its
own implicit transaction, so an error fails only that query. Results can be given back with `release`,
which lets later queries reuse them (bounded by `max_idle_results` and `max_retained_row_bytes`).

```rust
let find = con.prepare("SELECT name FROM users WHERE id = :id") ! panic("%{E.message}")
let pipeline = postgres.Pipeline.new(con) ! panic("%{E.message}")

// Ergonomic named query + fetch_all / fetch_one / fetch_row
let result = pipeline.query(find, .{ "id" => 1 }) ! panic("%{E.message}")
while result.next_row() {
    println(result.col_string(0))
}
result.release()

// Zero-map positional query
let fast = pipeline.start(find).arg(1).run() ! panic("%{E.message}")
fast.release()

// Atomic multi-statement batch sharing one Sync (rolls back together on error)
let results = pipeline.batch()
    .start(insert).arg("Ada").arg_bytes(raw_png).done() ! panic("%{E.message}")
    .add(find, .{ "id" => 1 }) ! panic("%{E.message}")
    .run() ! panic("%{E.message}")
each results as r : r.release()
```

For multi-worker servers, `PipelinePool` manages a thread-local pool of lazy `PipelineSlot` connections
with shared prepared statements, least-loaded routing, retry backoff, and automatic dead-slot recovery:

```rust
let pool = postgres.PipelinePool.new(fn() postgres.Connection !postgres.Error {
    return postgres.connect_url(dsn, postgres.SslMode.disable) !>
}, 4)
let q_find = pool.prepare("SELECT id, name FROM users WHERE id = :id")

// Zero-map positional or named query routed to the least-loaded open slot
let res = (pool.start(q_find) ! panic("%{E.message}")).arg(1).run() ! panic("%{E.message}")
res.release()
```

## Notifications & Notices

A connection that ran `LISTEN channel` collects what other sessions send with `NOTIFY`, and
`wait_notification` waits for the next one. It returns null when none arrives within the timeout
(0 waits forever), and inside a coroutine only that coroutine waits:

```rust
db.query("LISTEN jobs") ! panic("%{E.message}")
while true {
    let job = db.wait_notification(30_000) ! panic("%{E.message}")
    if isset(job) : println("new job: " + job.payload)
}
```

Notifications that arrive while other queries run are kept in `db.notifications` until
`wait_notification` hands them out. For server notices (`NOTICE`, `WARNING`), set `db.on_notice`
(or `ConnectOptions.on_notice`) to receive every `Notice` (`severity`, `sqlstate`, `message`,
`detail`, `hint`) instead of only `db.last_notice`.

## Bulk import and export

`COPY` moves many rows at once, far faster than an `INSERT` per row:

```rust
// Small/medium in-memory batches
db.copy_rows("users", .{ "name", "age" }, .{ .{ "Ada", 36 }, .{ "Bob", null } }) ! panic("%{E.message}")

// Streaming writer for millions of rows without materializing all rows in memory
let writer = db.begin_copy_rows("users", .{ "name", "age", "avatar" }) ! panic("%{E.message}")
each 0 .. 10000 as i {
    writer.write_value("user " + i) ! panic("%{E.message}")
    writer.write_value(i) ! panic("%{E.message}")
    writer.write_bytes(raw_bytes) ! panic("%{E.message}")
    writer.end_row() ! panic("%{E.message}")
}
let loaded = writer.finish() ! panic("%{E.message}")

// Raw byte slice or io.Reader straight into a table
db.copy_in_bytes("COPY users (name, age) FROM STDIN (FORMAT csv, HEADER)", csv_bytes) ! panic("%{E.message}")
let file = fs.stream("users.csv") ! panic("cannot open the file")
db.copy_in("COPY users (name, age) FROM STDIN (FORMAT csv, HEADER)", file) ! panic("%{E.message}")

// A query out to any writer
let out = ByteBuffer.new()
db.copy_out("COPY (SELECT name, age FROM users) TO STDOUT (FORMAT csv, HEADER)", out) ! panic("%{E.message}")
```

Each returns the number of rows. When a row is malformed, reading fails, or `writer.abort()` is
called, the copy is called off and none of its rows are kept.

## With valk-sql

`postgres.database(con)` turns a connection into a `sql.Db` of the
[valk-sql](https://github.com/0xlorenz/valk-sql) package, which gives every database the same
API: a query builder, migrations, connection pools, and rows read into your own classes. The
same program then runs on another database by opening it with that driver instead.

```rust
use sql
use postgres

let db = postgres.database(postgres.connect("127.0.0.1", "user", "password", "app") ! panic("%{E.message}"))
db.exec("INSERT INTO users (name, age) VALUES (:name, :age)", .{ "name" => "Ada", "age" => 36 }) ! panic("%{E.message}")
let rows = db.all("SELECT * FROM users WHERE age > :age", .{ "age" => 18 }) ! panic("%{E.message}")
```

The connection's own API stays available next to it.

## Development

`make deps` fetches the `valk-sql` package the `database()` adapter needs; the tests build
against it from `vendor/`.

`./tests/servers.sh up` starts the PostgreSQL containers the tests use (Docker), `make test` runs the tests
and `./tests/servers.sh down` removes the containers. `make example` builds and runs the local example.
Override the compiler with `make vc=/path/to/valk test`. `make docs` regenerates the API
documentation in `docs/api.md` (signatures) and `docs/api-full.md` (with descriptions).

## Benchmark

`./bench/run.sh` runs the same scenarios in Valk, Go (pgx) and Rust (tokio-postgres) on one connection.
Operations per second, local PostgreSQL 16:

| scenario              | valk      | go        | rust      |
| --------------------- | --------- | --------- | --------- |
| ping                  | 40,300    | 35,300    | 36,800    |
| select_by_id          | 26,600    | 24,900    | 27,800    |
| fetch_rows            | 4,620,000 | 5,410,000 | 4,920,000 |
| fetch_rows (fast api) | 6,270,000 | -         | -         |
| insert                | 35,900    | 32,300    | 34,800    |
