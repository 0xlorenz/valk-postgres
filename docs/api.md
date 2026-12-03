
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
