
# Documentation

Namespaces: [main](#main)

---

# main

## Enums for 'main'

```js
// How SCRAM-SHA-256 authentication uses TLS channel binding (`SCRAM-SHA-256-PLUS`).
+ enum ChannelBinding { disable, prefer, require }
// Transaction isolation level for `Connection.begin_with`.
+ enum IsolationLevel { read_uncommitted, read_committed, repeatable_read, serializable }
// How `connect` treats SSL.
+ enum SslMode { disable, prefer, require, verify_ca, verify_full }
// The kinds of `Value`.
+ enum TYPE { null, int, float, string, bool, array, bytes }
```

### ChannelBinding

How SCRAM-SHA-256 authentication uses TLS channel binding (`SCRAM-SHA-256-PLUS`).

### IsolationLevel

Transaction isolation level for `Connection.begin_with`.

### SslMode

How `connect` treats SSL.

### TYPE

The kinds of `Value`.

## Functions for 'main'

```js
// Opens a connection and logs in.
+ fn connect(host: String, user: String, password: String, db: ?String, port: u32 (5432), ssl: SslMode (SslMode.prefer)) Connection !Error
// Opens a connection using full `ConnectOptions` (timeouts, SSL, custom runtime parameters, statement cache size, message size limit, channel binding, and notice handler).
+ fn connect_options(options: ConnectOptions) Connection !Error
// Opens a connection over a Unix domain socket and logs in.
+ fn connect_unix(socket_path: String, user: String, password: String, db: ?String (null), port: u32 (5432)) Connection !Error
// Opens a connection from a PostgreSQL URL such as `postgres://user:pass@host:5432/dbname?sslmode=disable`.
+ fn connect_url(dsn: String, default_ssl: SslMode (SslMode.prefer)) Connection !Error
// Same as `connect`, with SSL settings beyond the mode: the CA file that the server certificate must lead to, and a client certificate for a server that asks for one.
+ fn connect_with(host: String, user: String, password: String, db: ?String, port: u32, ssl: SslOptions) Connection !Error
// Converts any supported value (integers, floats, bools, strings, json values, arrays of those, and nullable versions) into a `Value`.
+ fn convert(ndata: $T) Value
// Returns the connection as a `sql.Db`, the database type of the `valk-sql` package.
+ fn database(con: Connection) Db
// Parses a PostgreSQL text array literal (such as `{1,2,3}`, `{"a\"b",NULL}`, `{{1,2},{3,4}}`, or `[1:2]={a,b}`) into an `Array[Value]`.
+ fn parse_pg_array(text: String, max_depth: uint (64)) Array[Value] !Error
// Byte-slice form of `parse_pg_array`.
+ fn parse_pg_array_bytes(data: local &[u8], max_depth: uint (64)) Array[Value] !Error
// Parses a PostgreSQL connection URL (such as `postgres://user:pass@host:5432/dbname?sslmode=require`) into `ConnectOptions` without dialing.
+ fn parse_url(dsn: String, default_ssl: SslMode (SslMode.prefer)) ConnectOptions !Error
```

### connect

Opens a connection and logs in.

`host` may be a host name, an IP address, or a Unix domain socket path starting with `/`
(or `@` for a Linux abstract socket). When `host` is a directory, `.s.PGSQL.<port>` is
appended following PostgreSQL conventions.
`db` is the database to connect to, or null for the database named after the user.
`ssl` decides whether the connection is upgraded to SSL before logging in (see `SslMode`);
`prefer` skips SSL over Unix domain sockets.
Supported authentication methods: trust, password (cleartext), md5, SCRAM-SHA-256 and
SCRAM-SHA-256-PLUS.

### connect_options

Opens a connection using full `ConnectOptions` (timeouts, SSL, custom runtime parameters,
statement cache size, message size limit, channel binding, and notice handler).

### connect_unix

Opens a connection over a Unix domain socket and logs in.

`socket_path` may be the socket file itself (for example `/var/run/postgresql/.s.PGSQL.5432`),
a directory containing `.s.PGSQL.<port>` (for example `/var/run/postgresql`), or a Linux
abstract socket starting with `@`.

### connect_url

Opens a connection from a PostgreSQL URL such as `postgres://user:pass@host:5432/dbname?sslmode=disable`.

See `parse_url` for all supported URI components and query parameters.

### connect_with

Same as `connect`, with SSL settings beyond the mode: the CA file that the server
certificate must lead to, and a client certificate for a server that asks for one.

```valk
let con = postgres.connect_with("db.internal", "app", "", "app", 5432, postgres.SslOptions {
    ca_file: "/etc/ssl/db-ca.pem"
    certificate_file: "/etc/ssl/app.crt"
    private_key_file: "/etc/ssl/app.key"
}) ! panic("%{E.message}")
```

### convert

Converts any supported value (integers, floats, bools, strings, json values, arrays of
those, and nullable versions) into a `Value`.

### database

Returns the connection as a `sql.Db`, the database type of the `valk-sql` package.

Everything `valk-sql` offers — the query builder, migrations, pools, rows read into your own
classes — then works on this database, and the same code runs on SQLite or MySQL by opening
it with their driver instead.

The connection itself stays usable: this is a view of it, not a replacement.

```valk
use sql
use postgres

let db = postgres.database(postgres.connect("127.0.0.1", "user", "password", "app") ! panic("%{E.message}"))
db.exec("INSERT INTO users (name) VALUES (:name)", .{ "name" => "Ada" }) ! panic("%{E.message}")
```

### parse_pg_array

Parses a PostgreSQL text array literal (such as `{1,2,3}`, `{"a\"b",NULL}`,
`{{1,2},{3,4}}`, or `[1:2]={a,b}`) into an `Array[Value]`.

Unquoted `NULL` (case-insensitive) becomes `Value.null()`; nested braces become
nested `TYPE.array` values; other elements become `TYPE.string` values.

### parse_pg_array_bytes

Byte-slice form of `parse_pg_array`.

### parse_url

Parses a PostgreSQL connection URL (such as `postgres://user:pass@host:5432/dbname?sslmode=require`)
into `ConnectOptions` without dialing.

Supports `postgres://` and `postgresql://` schemes, percent-encoded user/password/database,
IPv6 literals (`[::1]`), Unix socket directories via `?host=/var/run/postgresql`, and query
parameters: `host`, `port`, `user`, `password`, `dbname`, `sslmode` (`disable`, `prefer`,
`require`, `verify-ca`, `verify-full`), `sslrootcert`, `sslcert`, `sslkey`, `sslpassword`,
`channel_binding` (`disable`, `prefer`, `require`), `connect_timeout` (seconds),
`connect_timeout_ms`, `application_name`, `statement_cache_size`, `max_message_size`,
and `options`.

## Classes for 'main'

```js
// Token that cancels an in-progress query on a connection via PostgreSQL's `CancelRequest` protocol.
+ class CancelToken {
    // Backend process id that will be cancelled.
    ~ process_id: u32

    // Sends a PostgreSQL `CancelRequest` to abort the currently running query on the target backend.
    + fn cancel() void !Error
}
```

### CancelToken

Token that cancels an in-progress query on a connection via PostgreSQL's `CancelRequest` protocol.

Obtain one with `Connection.cancel_token()`; calling `cancel()` opens a short-lived socket
to the server and requests cancellation of whatever query the backend is currently executing.

#### process_id

Backend process id that will be cancelled.

#### cancel

Sends a PostgreSQL `CancelRequest` to abort the currently running query on the target backend.

Note that per the PostgreSQL protocol, cancellation is best-effort: the server does not
send a reply, and the target query throws an error with SQLSTATE `57014` (`query_canceled`)
if it was still running when the request arrived.

```js
// Full connection settings for `connect_options` and `parse_url`.
+ class ConnectOptions {
    // Value sent for the PostgreSQL `application_name` startup parameter, when non-empty.
    + application_name: String
    // SCRAM-SHA-256 TLS channel binding mode (`disable`, `prefer`, or `require`).
    + channel_binding: ChannelBinding
    // Timeout in milliseconds for dialing, TLS handshake, and startup authentication; 0 waits forever.
    + connect_timeout_ms: uint
    // Database name, or null for the server's default (named after `user`).
    + db: ?String
    // Host name, IP address, Unix socket directory/path starting with `/`, or Linux abstract socket starting with `@`.
    + host: String
    // Maximum allowed server message frame size in bytes (default 64 MiB); 0 disables the limit.
    + max_message_size: uint
    // Optional callback invoked for every server notice (`NOTICE`, `WARNING`, ...).
    + on_notice: ?fn(Notice)()
    // Additional runtime startup parameters sent to the server (for example `search_path`, `statement_timeout`, `TimeZone`, or `options`).
    + parameters: ?Map[String]
    // Password for cleartext, MD5, or SCRAM-SHA-256 authentication.
    + password: String
    // TCP port (or `.s.PGSQL.<port>` suffix when `host` is a Unix socket directory).
    + port: u32
    // Socket read timeout in milliseconds after startup; 0 waits forever (the default).
    + read_timeout_ms: uint
    // SSL/TLS settings.
    + ssl: SslOptions
    // Per-connection prepared statement cache size; 0 disables statement caching (recommended for PgBouncer transaction pooling).
    + statement_cache_size: uint
    // PostgreSQL user name.
    + user: String
    // Socket write timeout in milliseconds after startup; 0 waits forever (the default).
    + write_timeout_ms: uint
}
```

### ConnectOptions

Full connection settings for `connect_options` and `parse_url`.

#### application_name

Value sent for the PostgreSQL `application_name` startup parameter, when non-empty.

#### channel_binding

SCRAM-SHA-256 TLS channel binding mode (`disable`, `prefer`, or `require`).

#### connect_timeout_ms

Timeout in milliseconds for dialing, TLS handshake, and startup authentication; 0 waits forever.

#### db

Database name, or null for the server's default (named after `user`).

#### host

Host name, IP address, Unix socket directory/path starting with `/`, or Linux abstract socket starting with `@`.

#### max_message_size

Maximum allowed server message frame size in bytes (default 64 MiB); 0 disables the limit.

#### on_notice

Optional callback invoked for every server notice (`NOTICE`, `WARNING`, ...).

#### parameters

Additional runtime startup parameters sent to the server (for example `search_path`,
`statement_timeout`, `TimeZone`, or `options`).

#### password

Password for cleartext, MD5, or SCRAM-SHA-256 authentication.

#### port

TCP port (or `.s.PGSQL.<port>` suffix when `host` is a Unix socket directory).

#### read_timeout_ms

Socket read timeout in milliseconds after startup; 0 waits forever (the default).

#### ssl

SSL/TLS settings.

#### statement_cache_size

Per-connection prepared statement cache size; 0 disables statement caching (recommended
for PgBouncer transaction pooling).

#### user

PostgreSQL user name.

#### write_timeout_ms

Socket write timeout in milliseconds after startup; 0 waits forever (the default).

```js
+ class Connection {
    // Rows affected by the last completed command (`INSERT`, `UPDATE`, `DELETE`, ...). For a `SELECT` it is the row count, known once every row has been fetched.
    ~ affected_rows: uint
    ~ closed: bool
    // Command tag of the last completed command, such as `INSERT 0 1`.
    ~ command_tag: String
    + debug: bool
    + debug_bytes: bool
    // Message of the last notice (`NOTICE`, `WARNING`, ...) the server sent.
    ~ last_notice: String
    // Maximum allowed server message frame size in bytes (default 64 MiB); 0 disables the limit.
    + max_message_size: uint
    // Notifications received through `LISTEN`, oldest first. Remove what you have handled.
    ~ notifications: Array[Notification]
    // Optional callback invoked for every server notice (`NOTICE`, `WARNING`, ...).
    + on_notice: ?fn(Notice)()
    // Runtime parameters reported by the server, such as `server_version` and `TimeZone`.
    ~ parameters: Map[String]
    // Process id of the server backend serving this connection.
    ~ process_id: u32
    // Counts the statements that have run, so that the rows of a query can tell whether another statement took the connection from under them.
    ~+ query_serial: uint
    // Number of prepared statements kept per connection. Single statement queries are prepared once and reused while they stay in the cache. Set to `0` to disable caching and use the unnamed statement (required for PgBouncer transaction pooling).
    + statement_cache_size: uint
    // Transaction status of the last ReadyForQuery: 'I' idle, 'T' in a transaction, 'E' in a failed transaction.
    ~ transaction_status: u8

    // Runs `BEGIN`.
    + fn begin() void !Error
    // Starts a streaming `COPY table (columns...) FROM STDIN` session and returns a `CopyWriter` so millions of rows can be streamed without materializing an `Array[Array[?Value]]`.
    + fn begin_copy_rows(table: String, columns: Array[String]) CopyWriter !Error
    // Opens a transaction with optional isolation level, read-only, and deferrable modes.
    + fn begin_with(isolation: ?IsolationLevel (null), read_only: bool (false), deferrable: bool (false)) void !Error
    // Binds a value to the `:name` placeholder of the next query.
    + fn bind(name: String, value: $T) void
    // Binds a value to the next `?` placeholder of the next query. Values that are not consumed by a `?` are bound to the `$1`, `$2`, ... placeholders in order.
    + fn bindv(value: $T) void
    // Sends a `CancelRequest` to abort the currently running query on this connection.
    + fn cancel() void !Error
    // Returns a `CancelToken` that can cancel a running query on this connection from another coroutine.
    + fn cancel_token() CancelToken !Error
    // Removes the values bound with `bind` and `bindv`.
    + fn clear_binds() void
    // Closes and removes every statement in the connection's automatic statement cache.
    + fn clear_statement_cache() void !Error
    // Closes the connection. Further calls throw `closed`.
    + fn close() void
    // Returns whether column `index` arrived in binary format. A prepared query that runs again receives integers, floats, bools, bytea, uuid, dates and timestamps in binary form, decoded transparently by the `col_*` methods.
    + fn col_binary(index: uint) bool
    // Returns column `index` as a bool: true for `t`, `true`, `yes`, `on` (case-insensitive) and non-zero finite numbers.
    + fn col_bool(index: uint) bool
    // Returns the raw bytes of column `index` (`bytea` decoded to raw bytes, "" for NULL).
    + fn col_bytes(index: uint) String
    // Appends the raw bytes of column `index` to `out` and returns the bytes written (0 for NULL). For `bytea` columns, binary values are copied directly without hex decoding, and text `\x...` values are decoded in place.
    + fn col_bytes_into(index: uint, out: ByteBuffer) uint
    // Returns the number of columns of the current result.
    + fn col_count() uint
    // Returns column `index` as a float, 0 for NULL or text that is not a number.
    + fn col_float(index: uint) float
    // Returns the index of the column named `name`.
    + fn col_index(name: String) uint !LookupError
    // Returns column `index` as an integer, 0 for NULL or text that is not a number.
    + fn col_int(index: uint) int
    // Returns whether column `index` of the current row is NULL (or missing).
    + fn col_is_null(index: uint) bool
    // Returns the name of column `index`, or "" when there is no such column.
    + fn col_name(index: uint) String
    // Returns column `index` as a new string, "" for NULL.
    + fn col_string(index: uint) String
    // Returns the type oid of column `index` (`pg_type.oid`), or 0 when there is no such column.
    + fn col_type(index: uint) uint
    // Returns column `index` as a `Value`, typed by the column type like `fetch_row` does.
    + fn col_value(index: uint) Value
    // Appends the text value of column `index` to `out` and returns the bytes written (0 for NULL). Copies out of the receive buffer, so `out` owns the bytes independently.
    + fn col_write(index: uint, out: ByteBuffer) uint
    // Writes the text value of column `index` into any `io.Writer` and returns the bytes written (0 for NULL).
    + fn col_write_into(index: uint, out: Writer) uint !Error
    // Runs `COMMIT`.
    + fn commit() void !Error
    // Runs a `COPY ... FROM STDIN` statement and sends it everything `data` reads, such as a CSV file. Returns the number of rows copied.
    + fn copy_in(statement: String, data: Reader) uint !Error
    // Runs a `COPY ... FROM STDIN` statement and sends raw bytes from `data` directly in chunked `CopyData` frames without allocating a `ByteReader`. Returns the rows copied.
    + fn copy_in_bytes(statement: String, data: local &[u8]) uint !Error
    // Runs a `COPY ... TO STDOUT` statement and writes what the server sends to `out`, such as a file. Returns the number of rows copied.
    + fn copy_out(statement: String, out: Writer) uint !Error
    // Inserts `rows` into `table` with one `COPY`, which is many times faster than an `INSERT` per row. Every row holds the values of `columns` in that order; null stores NULL. Returns the number of rows.
    + fn copy_rows(table: String, columns: Array[String], rows: Array[Array[?Value]]) uint !Error
    // Runs a query, discards any returned rows, and returns the number of affected rows.
    + fn exec(q: String, binds: ?Map[?Value] (null)) uint !Error
    // Fetches every remaining row.
    + fn fetch_all() Array[Map[Value]] !Error
    // Fetches the next row and discards the rest. Returns null when there is no row.
    + fn fetch_one() ?Map[Value] !Error
    // Reads the next row into `row` (cleared first), keyed by column name. Returns false when there are no more rows. A query with several statements continues into the rows of the next statement.
    + fn fetch_row(row: Map[Value]) bool !Error
    // Returns whether a transaction is open (`BEGIN` was sent and not yet committed or rolled back).
    + fn in_transaction() bool
    // Reads the next row without building a map. Its columns are read with the `col_*` methods and stay valid until the next `next_row`, `fetch_row` or `query`. Returns false when there are no more rows.
    + fn next_row() bool !Error
    // Checks that the connection is alive by sending a lightweight empty protocol query.
    + fn ping() void !Error
    // Prepares a statement on the server, to run many times with other values each time.
    + fn prepare(sql: String) Statement !Error
    // Runs a query. Rows, if any, are read with `fetch_row`, `fetch_one`, `fetch_all` or `next_row`.
    + fn query(q: String, binds: ?Map[?Value] (null)) void !Error
    // Releases a named savepoint (`RELEASE SAVEPOINT "name"`).
    + fn release_savepoint(name: String) void !Error
    // Runs `ROLLBACK`.
    + fn rollback() void !Error
    // Rolls back to a named savepoint without closing the transaction (`ROLLBACK TO SAVEPOINT "name"`).
    + fn rollback_to(name: String) void !Error
    // Creates a named savepoint inside an open transaction (`SAVEPOINT "name"`).
    + fn savepoint(name: String) void !Error
    // Returns the version string reported by the server (for example `16.4`).
    + fn server_version() String
    // Sets the socket read and write timeouts in milliseconds; 0 waits forever (the default).
    + fn set_timeouts(read_timeout_ms: uint, write_timeout_ms: uint) void
    // Returns whether the connection is encrypted with SSL.
    + fn ssl_enabled() bool
    // Runs `body` inside a transaction: commits when `body` returns normally, or rolls back and rethrows when `body` throws an error.
    + fn transaction(body: fn(Connection)(!Error)) void !Error
    // Waits for a notification on a channel this connection listens to (`LISTEN name`) and returns the oldest one, or null when none arrives within `timeout_ms`; 0 waits forever.
    + fn wait_notification(timeout_ms: uint (0)) ?Notification !Error
}
```

#### affected_rows

Rows affected by the last completed command (`INSERT`, `UPDATE`, `DELETE`, ...).
For a `SELECT` it is the row count, known once every row has been fetched.

#### command_tag

Command tag of the last completed command, such as `INSERT 0 1`.

#### last_notice

Message of the last notice (`NOTICE`, `WARNING`, ...) the server sent.

#### max_message_size

Maximum allowed server message frame size in bytes (default 64 MiB); 0 disables the limit.

#### notifications

Notifications received through `LISTEN`, oldest first. Remove what you have handled.

#### on_notice

Optional callback invoked for every server notice (`NOTICE`, `WARNING`, ...).

#### parameters

Runtime parameters reported by the server, such as `server_version` and `TimeZone`.

#### process_id

Process id of the server backend serving this connection.

#### query_serial

Counts the statements that have run, so that the rows of a query can tell whether
another statement took the connection from under them.

#### statement_cache_size

Number of prepared statements kept per connection. Single statement queries are
prepared once and reused while they stay in the cache. Set to `0` to disable caching
and use the unnamed statement (required for PgBouncer transaction pooling).

#### transaction_status

Transaction status of the last ReadyForQuery: 'I' idle, 'T' in a transaction, 'E' in a failed transaction.

#### begin

Runs `BEGIN`.

#### begin_copy_rows

Starts a streaming `COPY table (columns...) FROM STDIN` session and returns a `CopyWriter`
so millions of rows can be streamed without materializing an `Array[Array[?Value]]`.

#### begin_with

Opens a transaction with optional isolation level, read-only, and deferrable modes.

#### bind

Binds a value to the `:name` placeholder of the next query.

#### bindv

Binds a value to the next `?` placeholder of the next query. Values that are not
consumed by a `?` are bound to the `$1`, `$2`, ... placeholders in order.

#### cancel

Sends a `CancelRequest` to abort the currently running query on this connection.

#### cancel_token

Returns a `CancelToken` that can cancel a running query on this connection from another coroutine.

#### clear_binds

Removes the values bound with `bind` and `bindv`.

#### clear_statement_cache

Closes and removes every statement in the connection's automatic statement cache.

#### close

Closes the connection. Further calls throw `closed`.

#### col_binary

Returns whether column `index` arrived in binary format. A prepared query that runs
again receives integers, floats, bools, bytea, uuid, dates and timestamps in binary
form, decoded transparently by the `col_*` methods.

#### col_bool

Returns column `index` as a bool: true for `t`, `true`, `yes`, `on` (case-insensitive)
and non-zero finite numbers.

#### col_bytes

Returns the raw bytes of column `index` (`bytea` decoded to raw bytes, "" for NULL).

#### col_bytes_into

Appends the raw bytes of column `index` to `out` and returns the bytes written
(0 for NULL). For `bytea` columns, binary values are copied directly without hex
decoding, and text `\x...` values are decoded in place.

#### col_count

Returns the number of columns of the current result.

#### col_float

Returns column `index` as a float, 0 for NULL or text that is not a number.

#### col_index

Returns the index of the column named `name`.

#### col_int

Returns column `index` as an integer, 0 for NULL or text that is not a number.

#### col_is_null

Returns whether column `index` of the current row is NULL (or missing).

#### col_name

Returns the name of column `index`, or "" when there is no such column.

#### col_string

Returns column `index` as a new string, "" for NULL.

#### col_type

Returns the type oid of column `index` (`pg_type.oid`), or 0 when there is no such column.

#### col_value

Returns column `index` as a `Value`, typed by the column type like `fetch_row` does.

#### col_write

Appends the text value of column `index` to `out` and returns the bytes written
(0 for NULL). Copies out of the receive buffer, so `out` owns the bytes independently.

#### col_write_into

Writes the text value of column `index` into any `io.Writer` and returns the bytes
written (0 for NULL).

#### commit

Runs `COMMIT`.

#### copy_in

Runs a `COPY ... FROM STDIN` statement and sends it everything `data` reads, such as a
CSV file. Returns the number of rows copied.

The data must be in the format the statement names: text (tab separated, the default),
`csv` or `binary`. When reading `data` fails, the copy is called off and nothing of it is
stored.

```valk
let file = fs.stream("users.csv") ! panic("cannot open the file")
let count = con.copy_in("COPY users (name, email) FROM STDIN (FORMAT csv, HEADER)", file) ! panic("%{E.message}")
```

#### copy_in_bytes

Runs a `COPY ... FROM STDIN` statement and sends raw bytes from `data` directly in
chunked `CopyData` frames without allocating a `ByteReader`. Returns the rows copied.

#### copy_out

Runs a `COPY ... TO STDOUT` statement and writes what the server sends to `out`, such
as a file. Returns the number of rows copied.

```valk
let file = fs.stream("users.csv", fs.OpenOptions { write: true, create: true, truncate: true }) ! panic("cannot open the file")
con.copy_out("COPY (SELECT name, email FROM users) TO STDOUT (FORMAT csv, HEADER)", file) ! panic("%{E.message}")
```

#### copy_rows

Inserts `rows` into `table` with one `COPY`, which is many times faster than an `INSERT`
per row. Every row holds the values of `columns` in that order; null stores NULL.
Returns the number of rows.

The table and column names are quoted as given, so they must match exactly: the
lower case form of a name that was not quoted when the table was made. A name with a
schema is written `schema.table`.

```valk
con.copy_rows("users", .{ "name", "age" }, .{ .{ "Ada", 36 }, .{ "Bob", null } }) ! panic("%{E.message}")
```

#### exec

Runs a query, discards any returned rows, and returns the number of affected rows.

Convenient for `INSERT`, `UPDATE`, `DELETE`, and DDL statements without needing
`fetch_*` or reading `affected_rows` separately.

#### fetch_all

Fetches every remaining row.

#### fetch_one

Fetches the next row and discards the rest. Returns null when there is no row.

#### fetch_row

Reads the next row into `row` (cleared first), keyed by column name. Returns false
when there are no more rows. A query with several statements continues into the
rows of the next statement.

#### in_transaction

Returns whether a transaction is open (`BEGIN` was sent and not yet committed or rolled back).

#### next_row

Reads the next row without building a map. Its columns are read with the `col_*`
methods and stay valid until the next `next_row`, `fetch_row` or `query`. Returns
false when there are no more rows.

#### ping

Checks that the connection is alive by sending a lightweight empty protocol query.

Allocates nothing and performs no SQL parsing or planning on the server.

#### prepare

Prepares a statement on the server, to run many times with other values each time.

The server parses and plans the SQL once, here; running the statement only sends its
values. Values go in by name, `:name`, and a name used twice takes the same value.

```valk
let find = con.prepare("SELECT * FROM users WHERE id = :id") ! panic("%{E.message}")
defer find.close()
find.query(.{ "id" => 1 }) ! panic("%{E.message}")
let user = con.fetch_one() ! panic("%{E.message}")
```

#### query

Runs a query. Rows, if any, are read with `fetch_row`, `fetch_one`, `fetch_all` or `next_row`.

Values in `binds` are bound to `:name` placeholders. Values bound earlier with `bind`
and `bindv` are used as well. A single statement is prepared and cached (when
`statement_cache_size > 0`), so that running it again is cheaper. A query may also
contain several statements separated by `;`; it is then sent as is and cannot have bound values.

#### release_savepoint

Releases a named savepoint (`RELEASE SAVEPOINT "name"`).

#### rollback

Runs `ROLLBACK`.

#### rollback_to

Rolls back to a named savepoint without closing the transaction (`ROLLBACK TO SAVEPOINT "name"`).

#### savepoint

Creates a named savepoint inside an open transaction (`SAVEPOINT "name"`).

#### server_version

Returns the version string reported by the server (for example `16.4`).

#### set_timeouts

Sets the socket read and write timeouts in milliseconds; 0 waits forever (the default).

#### ssl_enabled

Returns whether the connection is encrypted with SSL.

#### transaction

Runs `body` inside a transaction: commits when `body` returns normally, or rolls back
and rethrows when `body` throws an error.

#### wait_notification

Waits for a notification on a channel this connection listens to (`LISTEN name`) and
returns the oldest one, or null when none arrives within `timeout_ms`; 0 waits forever.

One that already arrived during another query is returned at once. The connection must
be idle: not in the middle of reading the rows of a query. Inside a coroutine only the
coroutine waits.

```valk
con.query("LISTEN jobs") ! panic("%{E.message}")
while true {
    let job = con.wait_notification(30_000) ! break
    if isset(job) : println("new job: " + job.payload)
}
```

```js
// Streaming writer for bulk loading rows into PostgreSQL via `Connection.begin_copy_rows`.
+ class CopyWriter {
    // Whether `finish()` or `abort()` has already completed.
    ~ finished: bool
    // Number of complete rows written so far.
    ~ row_count: uint

    // Cancels the COPY operation (`CopyFail`), discarding every row sent so far and leaving the connection usable.
    + fn abort(reason: String ("Copy aborted")) void !Error
    // Completes the current row and flushes buffered `CopyData` chunks when ready.
    + fn end_row() void !Error
    // Finishes the COPY operation (`CopyDone`), commits the rows, and returns the server's copied row count.
    + fn finish() uint !Error
    // Writes raw `bytea` bytes into the current row directly in hex-escaped COPY format.
    + fn write_bytes(data: local &[u8]) CopyWriter !Error
    // Writes a SQL `NULL` (`\N`) into the current row.
    + fn write_null() CopyWriter !Error
    // Writes one complete row of `values` into the COPY stream.
    + fn write_row(values: Array[?Value]) void !Error
    // Writes one value into the current row, returning this writer for chaining.
    + fn write_value(value: $T) CopyWriter !Error
}
```

### CopyWriter

Streaming writer for bulk loading rows into PostgreSQL via `Connection.begin_copy_rows`.

Streams rows directly over `COPY ... FROM STDIN` in chunked `CopyData` frames without
materializing all rows in memory. Write rows either one complete row at a time with
`write_row`, or cell-by-cell with `write_value` / `write_null` / `write_bytes` + `end_row`,
then call `finish()` (or `abort()` to discard everything sent so far).

```valk
let writer = con.begin_copy_rows("users", .{ "name", "age" }) ! panic("%{E.message}")
each 0 .. 10000 as i {
    writer.write_value("user " + i) !>
    writer.write_value(i) !>
    writer.end_row() !>
}
let count = writer.finish() ! panic("%{E.message}")
```

#### finished

Whether `finish()` or `abort()` has already completed.

#### row_count

Number of complete rows written so far.

#### abort

Cancels the COPY operation (`CopyFail`), discarding every row sent so far and leaving
the connection usable.

#### end_row

Completes the current row and flushes buffered `CopyData` chunks when ready.

#### finish

Finishes the COPY operation (`CopyDone`), commits the rows, and returns the server's
copied row count.

#### write_bytes

Writes raw `bytea` bytes into the current row directly in hex-escaped COPY format.

#### write_null

Writes a SQL `NULL` (`\N`) into the current row.

#### write_row

Writes one complete row of `values` into the COPY stream.

#### write_value

Writes one value into the current row, returning this writer for chaining.

Throws `error` if the writer is already finished or the row exceeds the column count.

```js
// Thrown by every operation of this package.
+ union Error {
    connect(String, String, String, String, String)
    ssl(String)
    auth(String, String, String, String, String)
    unsupported(String)
    protocol(String)
    error(String, String, String, String, String)
    closed(String)

    + get detail: String
    + get hint: String
    + get message: String
    + get severity: String
    + get sqlstate: String
    + fn to_string() String
}
```

### Error

Thrown by every operation of this package.

- `connect(message, sqlstate, severity, detail, hint)`: the TCP or Unix socket connection
  or the startup handshake failed.
- `ssl(message)`: SSL was required but could not be established.
- `auth(message, sqlstate, severity, detail, hint)`: the server rejected the credentials.
- `unsupported(message)`: the server asked for something this package does not implement.
- `protocol(message)`: the server sent bytes this package did not expect.
- `error(message, sqlstate, severity, detail, hint)`: the server reported an error for a
  query, or a query, bind, or copy error occurred. `sqlstate` holds the SQLSTATE (for
  example `42P01` for an unknown table, or `""`), `message`, `severity`, `detail` and `hint`
  the text the server sent.
- `closed(message)`: the connection or statement is closed.

```js
// A notice or warning sent asynchronously by the server (`NOTICE`, `WARNING`, ...).
+ class Notice {
    // Optional detail text, or "".
    + detail: String
    // Optional hint text, or "".
    + hint: String
    // Human-readable notice message.
    + message: String
    // Severity level, such as `NOTICE` or `WARNING`.
    + severity: String
    // SQLSTATE code, or "".
    + sqlstate: String
}
```

### Notice

A notice or warning sent asynchronously by the server (`NOTICE`, `WARNING`, ...).

#### detail

Optional detail text, or "".

#### hint

Optional hint text, or "".

#### message

Human-readable notice message.

#### severity

Severity level, such as `NOTICE` or `WARNING`.

#### sqlstate

SQLSTATE code, or "".

```js
// A notification received through `LISTEN`.
+ class Notification {
    // The channel name given to `NOTIFY`.
    + channel: String
    // The payload given to `NOTIFY`, or "".
    + payload: String
    // Process id of the backend that sent it.
    + process_id: u32
}
```

### Notification

A notification received through `LISTEN`.

#### channel

The channel name given to `NOTIFY`.

#### payload

The payload given to `NOTIFY`, or "".

#### process_id

Process id of the backend that sent it.

```js
// Runs prepared statements for many coroutines of one thread over one connection, without waiting for each result before sending the next query.
+ class Pipeline {
    // Whether the pipeline stopped working, after `close` or a connection failure.
    ~ closed: bool
    // Why the connection stopped working; every query after that throws `closed`.
    ~ failure: String
    // Maximum number of released `PipelineResult` objects kept in the pool (default 64).
    + max_idle_results: uint
    // Maximum `rows` buffer capacity retained when a `PipelineResult` is released (default 256 KiB).
    + max_retained_row_bytes: uint

    // Starts an atomic multi-statement pipelined batch: all added statements share a single `Sync`, so PostgreSQL executes them in one implicit transaction (rolling back the whole batch if any statement fails) in a single round trip.
    + fn batch() PipelineBatch
    // Stops the pipeline and closes its connection. Queries still waiting throw `closed`.
    + fn close() void
    // Takes over `con`, whose prepared statements stay usable through `query`.
    + static fn new(con: Connection) Pipeline !Error
    // Prepares a new statement on this pipeline's connection without interrupting in-flight pipelined queries.
    + fn prepare(sql: String) Statement !Error
    // Runs `statement` with `values` bound to its `:name` placeholders and returns its rows once they arrived. The calling coroutine waits; other coroutines keep running and may add their queries meanwhile.
    + fn query(statement: Statement, values: ?Map[?Value] (null)) PipelineResult !Error
    // Starts a query of `statement` whose values follow with `arg`, in the order of its placeholders, and which `run` sends: `pipeline.start(find).arg(id).run()`.
    + fn start(statement: Statement) PipelineQuery
    // The number of queries that were sent or queued and have no result yet.
    + fn waiting() uint
}
```

### Pipeline

Runs prepared statements for many coroutines of one thread over one connection, without
waiting for each result before sending the next query.

Queries that coroutines start while the previous batch is on its way go out together in
one write, and the results come back in one stream, so a busy server makes far fewer
round trips and system calls than with a connection per query. Each query is its own
implicit transaction: an error fails that query only. Use `batch()` to send several
statements sharing a single `Sync` as one atomic transaction.

A pipeline belongs to the thread that made it; its connection must not be used directly
any more.

```valk
let pipeline = postgres.Pipeline.new(con) ! panic("%{E.message}")
let find = con.prepare("SELECT name FROM users WHERE id = :id") ! panic("%{E.message}")
let result = pipeline.query(find, .{ "id" => 1 }) ! panic("%{E.message}")
while result.next_row() : println(result.col_string(0))
```

#### closed

Whether the pipeline stopped working, after `close` or a connection failure.

#### failure

Why the connection stopped working; every query after that throws `closed`.

#### max_idle_results

Maximum number of released `PipelineResult` objects kept in the pool (default 64).

#### max_retained_row_bytes

Maximum `rows` buffer capacity retained when a `PipelineResult` is released (default 256 KiB).

#### batch

Starts an atomic multi-statement pipelined batch: all added statements share a single
`Sync`, so PostgreSQL executes them in one implicit transaction (rolling back the whole
batch if any statement fails) in a single round trip.

#### close

Stops the pipeline and closes its connection. Queries still waiting throw `closed`.

#### new

Takes over `con`, whose prepared statements stay usable through `query`.

#### prepare

Prepares a new statement on this pipeline's connection without interrupting in-flight
pipelined queries.

#### query

Runs `statement` with `values` bound to its `:name` placeholders and returns its rows
once they arrived. The calling coroutine waits; other coroutines keep running and may
add their queries meanwhile.

Throws `error` with the SQLSTATE when the server rejects the query, and `closed` when
the connection failed.

#### start

Starts a query of `statement` whose values follow with `arg`, in the order of its
placeholders, and which `run` sends: `pipeline.start(find).arg(id).run()`.

The same as `query` without a map, so nothing is allocated per value. Call `run` on
it in the same expression; a started query that is never run is dropped.

#### waiting

The number of queries that were sent or queued and have no result yet.

```js
// An atomic multi-statement pipelined batch started with `Pipeline.batch()`.
+ class PipelineBatch {
    // Appends a prepared statement with named `values` to this batch.
    + fn add(statement: Statement, values: ?Map[?Value] (null)) PipelineBatch !Error
    // Number of statements queued in this batch.
    + fn length() uint
    // Sends every queued statement followed by a single `Sync` and returns their results in order. If any statement fails on the server, PostgreSQL rolls back the entire batch and `run()` throws the server error (releasing all batch results).
    + fn run() Array[PipelineResult] !Error
    // Starts adding a statement with positional `arg()` / `arg_bytes()` values; finish with `.done()`.
    + fn start(statement: Statement) PipelineBatchQuery
}
```

### PipelineBatch

An atomic multi-statement pipelined batch started with `Pipeline.batch()`.

Add statements with `add(stmt, values)` or zero-map `start(stmt).arg(...).done()`, then
send them all together sharing one `Sync` with `run()`.

#### add

Appends a prepared statement with named `values` to this batch.

#### length

Number of statements queued in this batch.

#### run

Sends every queued statement followed by a single `Sync` and returns their results in
order. If any statement fails on the server, PostgreSQL rolls back the entire batch and
`run()` throws the server error (releasing all batch results).

#### start

Starts adding a statement with positional `arg()` / `arg_bytes()` values; finish with `.done()`.

```js
// Positional argument builder for one statement inside a `PipelineBatch`.
+ class PipelineBatchQuery {
    // Adds the next positional value.
    + fn arg(value: $T) PipelineBatchQuery
    // Adds raw binary `bytea` bytes as the next positional argument.
    + fn arg_bytes(data: local &[u8]) PipelineBatchQuery
    // Finalizes this statement into the parent `PipelineBatch` and returns the batch for chaining.
    + fn done() PipelineBatch !Error
}
```

### PipelineBatchQuery

Positional argument builder for one statement inside a `PipelineBatch`.

#### arg

Adds the next positional value.

#### arg_bytes

Adds raw binary `bytea` bytes as the next positional argument.

#### done

Finalizes this statement into the parent `PipelineBatch` and returns the batch for chaining.

```js
// A thread-local pool of pipelined PostgreSQL connections with shared prepared statements.
+ class PipelinePool {
    // Minimum delay in milliseconds before retrying after connection attempts fail.
    + retry_delay_ms: uint
    // Maximum number of pipelined connections to open in this pool.
    + size: uint

    // Closes all open pipelines in this pool.
    + fn close() void
    // Number of currently open connections in this pool.
    + get length: uint
    // Creates a lazy pool of up to `size` pipelined connections opened via `open`.
    + static fn new(open: fn()(Connection !Error), size: uint (4), retry_delay_ms: uint (500)) PipelinePool
    // Picks the least-loaded open `PipelineSlot`, opening or recovering connections as needed.
    + fn pick() PipelineSlot !Error
    // Registers `sql` to be prepared on every connection opened by this pool, returning its statement handle index for `start(index)` / `query(index, ...)`.
    + fn prepare(sql: String) uint
    // Picks the least-loaded open slot and runs the prepared statement registered at `statement_index` with named `values`.
    + fn query(statement_index: uint, values: ?Map[?Value] (null)) PipelineResult !Error
    // Picks the least-loaded open slot and starts the prepared statement registered at `statement_index`.
    + fn start(statement_index: uint) PipelineQuery !Error
}
```

### PipelinePool

A thread-local pool of pipelined PostgreSQL connections with shared prepared statements.

Connections are opened lazily on the first `pick()`, `start()`, or `query()` call, so a
`PipelinePool` can live directly in a per-thread `global` on multi-worker HTTP servers.
Queries are routed to the least-loaded open pipeline (round-robin tie-breaking). Closed
slots are pruned and reopened automatically (respecting `retry_delay_ms`).

```valk
global pool: postgres.PipelinePool (create_pool())

fn create_pool() postgres.PipelinePool {
    let p = postgres.PipelinePool.new(fn() postgres.Connection !postgres.Error {
        return postgres.connect_url(dsn, postgres.SslMode.disable) !>
    }, 8)
    p.prepare("SELECT id, name FROM items WHERE id = :id")
    return p
}
```

#### retry_delay_ms

Minimum delay in milliseconds before retrying after connection attempts fail.

#### size

Maximum number of pipelined connections to open in this pool.

#### close

Closes all open pipelines in this pool.

#### length

Number of currently open connections in this pool.

#### new

Creates a lazy pool of up to `size` pipelined connections opened via `open`.

#### pick

Picks the least-loaded open `PipelineSlot`, opening or recovering connections as needed.

#### prepare

Registers `sql` to be prepared on every connection opened by this pool, returning its
statement handle index for `start(index)` / `query(index, ...)`.

May be called before or after connections are open; already-open slots prepare newly
registered statements automatically on first use.

#### query

Picks the least-loaded open slot and runs the prepared statement registered at
`statement_index` with named `values`.

#### start

Picks the least-loaded open slot and starts the prepared statement registered at `statement_index`.

```js
// A query of a prepared statement being built with `Pipeline.start`: add its values with `arg` / `arg_bytes`, in the order of the placeholders, then send it with `run`.
+ class PipelineQuery {
    // Adds the value of the next placeholder: an integer, float, bool, `String`, null for a nullable type, or anything `postgres.convert` takes. Returns the query, for chaining.
    + fn arg(value: $T) PipelineQuery
    // Adds raw binary `bytea` bytes as the next placeholder without hex expansion.
    + fn arg_bytes(data: local &[u8]) PipelineQuery
    // Sends the query and returns its rows once they arrived; see `Pipeline.query`.
    + fn run() PipelineResult !Error
}
```

### PipelineQuery

A query of a prepared statement being built with `Pipeline.start`: add its values with
`arg` / `arg_bytes`, in the order of the placeholders, then send it with `run`.

#### arg

Adds the value of the next placeholder: an integer, float, bool, `String`, null for a
nullable type, or anything `postgres.convert` takes. Returns the query, for chaining.

#### arg_bytes

Adds raw binary `bytea` bytes as the next placeholder without hex expansion.

#### run

Sends the query and returns its rows once they arrived; see `Pipeline.query`.

Throws `error` when the number of values does not match the placeholders.

```js
// The rows and outcome of one `Pipeline.query`. Rows are read with `next_row` and the `col_*` methods, or with `fetch_row` / `fetch_one` / `fetch_all`, like on a connection.
+ class PipelineResult {
    // The number of rows the command changed, or a `SELECT` found.
    ~ affected_rows: uint

    // Returns whether column `index` arrived in binary format.
    + fn col_binary(index: uint) bool
    // Returns column `index` as a bool: true for `t`, `true`, `yes`, `on` (case-insensitive) and non-zero finite numbers.
    + fn col_bool(index: uint) bool
    // Returns the raw bytes of column `index` (`bytea` decoded to raw bytes, "" for NULL).
    + fn col_bytes(index: uint) String
    // Appends the raw bytes of column `index` to `out` and returns the bytes written (0 for NULL). For `bytea` columns, binary values are copied directly without hex decoding, and text `\x...` values are decoded in place.
    + fn col_bytes_into(index: uint, out: ByteBuffer) uint
    // Returns the number of columns.
    + fn col_count() uint
    // Returns column `index` as a float, 0 for NULL or text that is not a number.
    + fn col_float(index: uint) float
    // Returns the index of the column named `name`.
    + fn col_index(name: String) uint !LookupError
    // Returns column `index` as an integer, 0 for NULL or text that is not a number. A binary timestamp gives its microseconds since 2000-01-01 UTC.
    + fn col_int(index: uint) int
    // Returns whether column `index` is NULL.
    + fn col_is_null(index: uint) bool
    // Returns the name of column `index`, or "" when there is no such column.
    + fn col_name(index: uint) String
    // Returns column `index` as a new string, "" for NULL.
    + fn col_string(index: uint) String
    // Returns the Postgres type OID of column `index`.
    + fn col_type(index: uint) uint
    // Returns column `index` as a `Value`, typed by the column type like `fetch_row` does.
    + fn col_value(index: uint) Value
    // Appends the text value of column `index` to `out` and returns the bytes written (0 for NULL). Copies out of the internal buffer, so `out` owns the bytes independently.
    + fn col_write(index: uint, out: ByteBuffer) uint
    // Writes the text value of column `index` into any `io.Writer` and returns the bytes written (0 for NULL).
    + fn col_write_into(index: uint, out: Writer) uint !Error
    // Fetches every remaining row as an `Array[Map[Value]]`.
    + fn fetch_all() Array[Map[Value]]
    // Fetches the next row as a `Map[Value]` and skips any remaining rows. Returns null when there is no row.
    + fn fetch_one() ?Map[Value]
    // Reads the next row into `row` (cleared first), keyed by column name. Returns false when there are no more rows.
    + fn fetch_row(row: Map[Value]) bool
    // Moves to the next row; false after the last one. Its columns are read with `col_*`.
    + fn next_row() bool
    // Gives the result back to its pipeline, which reuses it and its buffers for a later query. Optional: a result that is never released is freed like any other object. The result must not be used afterwards; calling `release` again has no effect.
    + fn release() void
}
```

### PipelineResult

The rows and outcome of one `Pipeline.query`. Rows are read with `next_row` and the
`col_*` methods, or with `fetch_row` / `fetch_one` / `fetch_all`, like on a connection.

#### affected_rows

The number of rows the command changed, or a `SELECT` found.

#### col_binary

Returns whether column `index` arrived in binary format.

#### col_bool

Returns column `index` as a bool: true for `t`, `true`, `yes`, `on` (case-insensitive)
and non-zero finite numbers.

#### col_bytes

Returns the raw bytes of column `index` (`bytea` decoded to raw bytes, "" for NULL).

#### col_bytes_into

Appends the raw bytes of column `index` to `out` and returns the bytes written
(0 for NULL). For `bytea` columns, binary values are copied directly without hex
decoding, and text `\x...` values are decoded in place.

#### col_count

Returns the number of columns.

#### col_float

Returns column `index` as a float, 0 for NULL or text that is not a number.

#### col_index

Returns the index of the column named `name`.

#### col_int

Returns column `index` as an integer, 0 for NULL or text that is not a number. A
binary timestamp gives its microseconds since 2000-01-01 UTC.

#### col_is_null

Returns whether column `index` is NULL.

#### col_name

Returns the name of column `index`, or "" when there is no such column.

#### col_string

Returns column `index` as a new string, "" for NULL.

#### col_type

Returns the Postgres type OID of column `index`.

#### col_value

Returns column `index` as a `Value`, typed by the column type like `fetch_row` does.

#### col_write

Appends the text value of column `index` to `out` and returns the bytes written
(0 for NULL). Copies out of the internal buffer, so `out` owns the bytes independently.

#### col_write_into

Writes the text value of column `index` into any `io.Writer` and returns the bytes
written (0 for NULL).

#### fetch_all

Fetches every remaining row as an `Array[Map[Value]]`.

#### fetch_one

Fetches the next row as a `Map[Value]` and skips any remaining rows. Returns null when
there is no row.

#### fetch_row

Reads the next row into `row` (cleared first), keyed by column name. Returns false
when there are no more rows.

#### next_row

Moves to the next row; false after the last one. Its columns are read with `col_*`.

#### release

Gives the result back to its pipeline, which reuses it and its buffers for a later
query. Optional: a result that is never released is freed like any other object. The
result must not be used afterwards; calling `release` again has no effect.

```js
// One pipelined connection inside a `PipelinePool`, together with its prepared statements.
+ class PipelineSlot {
    // The underlying pipelined connection.
    + pipe: Pipeline
    // Prepared statements registered through `PipelinePool.prepare`, indexed by handle.
    + statements: Array[Statement]

    // Closes this slot's pipeline and underlying connection.
    + fn close() void
    // Runs the prepared statement at `statement_index` with named `values` on this slot's pipeline.
    + fn query(statement_index: uint, values: ?Map[?Value] (null)) PipelineResult !Error
    // Starts the prepared statement at `statement_index` on this slot's pipeline.
    + fn start(statement_index: uint) PipelineQuery !Error
}
```

### PipelineSlot

One pipelined connection inside a `PipelinePool`, together with its prepared statements.

#### pipe

The underlying pipelined connection.

#### statements

Prepared statements registered through `PipelinePool.prepare`, indexed by handle.

#### close

Closes this slot's pipeline and underlying connection.

#### query

Runs the prepared statement at `statement_index` with named `values` on this slot's pipeline.

#### start

Starts the prepared statement at `statement_index` on this slot's pipeline.

```js
// SSL settings for `connect_with` and `ConnectOptions`.
+ class SslOptions {
    // A PEM file with CA certificates to trust besides the system store, for a server certificate from a private CA. Checked in `verify_ca` and `verify_full` modes.
    + ca_file: ?String
    // A PEM file with the client certificate, optionally followed by the intermediate certificates, sent when the server asks for one (`clientcert` in `pg_hba.conf`).
    + certificate_file: ?String
    // The password of an encrypted private key.
    + key_password: String
    // How SSL is used. The default verifies the server certificate and its host name.
    + mode: SslMode
    // The PEM private key of `certificate_file`. Null reads it from `certificate_file`.
    + private_key_file: ?String
    // Optional server host name override for TLS SNI and `verify_full` certificate matching (useful when connecting through a proxy or tunnel by IP).
    + server_name: ?String
}
```

### SslOptions

SSL settings for `connect_with` and `ConnectOptions`.

#### ca_file

A PEM file with CA certificates to trust besides the system store, for a server
certificate from a private CA. Checked in `verify_ca` and `verify_full` modes.

#### certificate_file

A PEM file with the client certificate, optionally followed by the intermediate
certificates, sent when the server asks for one (`clientcert` in `pg_hba.conf`).

#### key_password

The password of an encrypted private key.

#### mode

How SSL is used. The default verifies the server certificate and its host name.

#### private_key_file

The PEM private key of `certificate_file`. Null reads it from `certificate_file`.

#### server_name

Optional server host name override for TLS SNI and `verify_full` certificate matching
(useful when connecting through a proxy or tunnel by IP).

```js
// A statement prepared once on the server and run as often as needed, made by `Connection.prepare` or `Pipeline.prepare`.
+ class Statement {
    ~ closed: bool
    // The SQL the statement was prepared from.
    ~+ sql: String

    // Releases the statement on the server. Running it afterwards throws `closed`.
    + fn close() void
    // Runs the statement with `values` bound to its `:name` placeholders. Rows, if any, are read with `fetch_row`, `fetch_one`, `fetch_all` or `next_row` of the connection.
    + fn query(values: ?Map[?Value] (null)) void !Error
    // Runs the statement and returns how many rows it changed; for a `SELECT`, how many rows it found.
    + fn run(values: ?Map[?Value] (null)) uint !Error
    // Starts a positional execution of this statement without allocating a `Map` or `Value` objects: chain `.arg(...)` / `.arg_bytes(...)` in placeholder order and finish with `.query()` or `.run()`.
    + fn start() StatementQuery
}
```

### Statement

A statement prepared once on the server and run as often as needed, made by
`Connection.prepare` or `Pipeline.prepare`.

Its values go in by name (`query` / `run`) or positionally without allocating a map
(`start().arg(...).query()` / `.run()`), and its rows are read with the fetch methods
of the connection. `close` releases it on the server; closing the connection releases them all.

```valk
let insert = con.prepare("INSERT INTO users (name, age) VALUES (:name, :age)") ! panic("%{E.message}")
defer insert.close()
each people as person {
    insert.start().arg(person.name).arg(person.age).run() ! panic("%{E.message}")
}
```

#### sql

The SQL the statement was prepared from.

#### close

Releases the statement on the server. Running it afterwards throws `closed`.

#### query

Runs the statement with `values` bound to its `:name` placeholders. Rows, if any, are
read with `fetch_row`, `fetch_one`, `fetch_all` or `next_row` of the connection.

Every placeholder needs a value; a name without one throws. An array is sent as a
Postgres array, for `id = ANY(:ids)`.

#### run

Runs the statement and returns how many rows it changed; for a `SELECT`, how many rows
it found.

#### start

Starts a positional execution of this statement without allocating a `Map` or `Value`
objects: chain `.arg(...)` / `.arg_bytes(...)` in placeholder order and finish with
`.query()` or `.run()`.

```js
// A zero-map positional execution builder for `Statement.start()`: add values in placeholder order with `arg` / `arg_bytes`, then run with `query()` or `run()`.
+ class StatementQuery {
    // Adds the value of the next placeholder: an integer, float, bool, `String`, null for a nullable type, or anything `postgres.convert` takes. Returns the query for chaining.
    + fn arg(value: $T) StatementQuery
    // Adds raw binary `bytea` bytes as the next placeholder without hex expansion.
    + fn arg_bytes(data: local &[u8]) StatementQuery
    // Executes the statement on its connection; rows are then read with `next_row` or `fetch_*`.
    + fn query() void !Error
    // Executes the statement, discards any returned rows, and returns `affected_rows`.
    + fn run() uint !Error
}
```

### StatementQuery

A zero-map positional execution builder for `Statement.start()`: add values in placeholder
order with `arg` / `arg_bytes`, then run with `query()` or `run()`.

#### arg

Adds the value of the next placeholder: an integer, float, bool, `String`, null for a
nullable type, or anything `postgres.convert` takes. Returns the query for chaining.

#### arg_bytes

Adds raw binary `bytea` bytes as the next placeholder without hex expansion.

#### query

Executes the statement on its connection; rows are then read with `next_row` or `fetch_*`.

#### run

Executes the statement, discards any returned rows, and returns `affected_rows`.

```js
// A value read from a result row or bound to a query.
+ class Value {
    // The items when `type` is `array`.
    + array_items: ?Array[Value]
    // Which of the value kinds this is.
    + type: TYPE

    // Returns a binary `bytea` value copied from `data`. Bound directly in PostgreSQL binary wire format without hex expansion.
    + static fn bytes(data: local &[u8]) Value
    // Returns whether the value holds raw `bytea` bytes.
    + fn is_bytes() bool
    // Returns whether the value is NULL.
    + fn is_null() bool
    // Returns a NULL value.
    + static fn null() Value
    // Parses a PostgreSQL array literal (such as `{1,2,3}` or `{"a,b",NULL}`) into an `Array[Value]`. Returns the items directly for `TYPE.array`, or an empty array for NULL.
    + fn to_array(max_depth: uint (64)) Array[Value] !Error
    // Returns the value as a bool: `t`, `true`, `1`, `yes` and `on` (case-insensitive) are true for text, any non-zero finite number is true.
    + fn to_bool() bool
    // Like `to_bool`, but null for NULL.
    + fn to_bool_or_null() ?bool
    // Returns the raw bytes of a `bytea` column (`TYPE.bytes`, or hex-encoded `\x...` text).
    + fn to_bytes() String
    // Like `to_bytes`, but null for NULL.
    + fn to_bytes_or_null() ?String
    // Returns the value as a float; text is parsed, NULL is 0.
    + fn to_float() float
    // Like `to_float`, but null for NULL.
    + fn to_float_or_null() ?float
    // Returns the value as an integer; text is parsed, floats are truncated, NULL is 0.
    + fn to_int() int
    // Like `to_int`, but null for NULL.
    + fn to_int_or_null() ?int
    // Parses a `json`/`jsonb` column. Returns json null when the text is not valid JSON.
    + fn to_json() Value
    // Like `to_json`, but null for NULL.
    + fn to_json_or_null() ?(Value)
    // Returns the value as text: the text the server sent, a number, `true`/`false`, `\x...` hex for `bytes`, or an array literal like `{1,2}`. NULL becomes "".
    + fn to_string() String
    // Like `to_string`, but null for NULL.
    + fn to_string_or_null() ?String
}
```

### Value

A value read from a result row or bound to a query.

Integer columns become `int`, `float4`/`float8` columns `float`, `bool` columns `bool`,
`bytea` columns `bytes`, and every other column type (text, numeric, timestamps, json,
uuid, arrays, ...) keeps the text the server sent as `string`. The `to_*` methods convert
between them.

#### array_items

The items when `type` is `array`.

#### type

Which of the value kinds this is.

#### bytes

Returns a binary `bytea` value copied from `data`. Bound directly in PostgreSQL
binary wire format without hex expansion.

#### is_bytes

Returns whether the value holds raw `bytea` bytes.

#### is_null

Returns whether the value is NULL.

#### null

Returns a NULL value.

#### to_array

Parses a PostgreSQL array literal (such as `{1,2,3}` or `{"a,b",NULL}`) into an
`Array[Value]`. Returns the items directly for `TYPE.array`, or an empty array for NULL.

#### to_bool

Returns the value as a bool: `t`, `true`, `1`, `yes` and `on` (case-insensitive) are true
for text, any non-zero finite number is true.

#### to_bool_or_null

Like `to_bool`, but null for NULL.

#### to_bytes

Returns the raw bytes of a `bytea` column (`TYPE.bytes`, or hex-encoded `\x...` text).

Any other value is returned as its string form.

#### to_bytes_or_null

Like `to_bytes`, but null for NULL.

#### to_float

Returns the value as a float; text is parsed, NULL is 0.

#### to_float_or_null

Like `to_float`, but null for NULL.

#### to_int

Returns the value as an integer; text is parsed, floats are truncated, NULL is 0.

#### to_int_or_null

Like `to_int`, but null for NULL.

#### to_json

Parses a `json`/`jsonb` column. Returns json null when the text is not valid JSON.

#### to_json_or_null

Like `to_json`, but null for NULL.

#### to_string

Returns the value as text: the text the server sent, a number, `true`/`false`,
`\x...` hex for `bytes`, or an array literal like `{1,2}`. NULL becomes "".

#### to_string_or_null

Like `to_string`, but null for NULL.
