# OceanBase trace writer scheduling

Trace ingest, single-trace publication, publication chunks and backfill chunks
share one FIFO queue per process. Each transaction waits before borrowing a
database connection. Cancellation while queued skips the transaction. The
writer releases its turn after commit or rollback, including on a failed
transaction start. Log ingest bypasses this queue.

The queue assumes one OceanBase store per process. Separate processes still
compete for the same database row. The maintenance row remains authoritative
for deletion, migration and suspension. Admission logs report the operation,
wait in milliseconds and cancellation for failed waits and waits of at least
100 ms.

Set SIGNOZ_AIVISION_PUBLISH_CHUNK_SIZE to an integer from 1 through 24 to
reduce the default maximum of 25 traces per transaction. Other values keep
the default. Smaller chunks give queued writers more frequent turns and add
commit overhead. Earlier chunks can remain committed if a later chunk fails.
Each chunk checks the maintenance fence again. When publishing statistics,
the transaction checks tables, typed columns, primary keys and the generated
receipt in one metadata query. Results expire with the transaction.

An OTLP trace or log request that encounters mysql.ErrInvalidConn during
BeginTx receives HTTP 503 with Retry-After set to one second. The same error
during a write or commit remains HTTP 500 because the outcome may be unknown.

For remote OceanBase, set SIGNOZ_AIVISION_SNAPSHOT_CHUNK_SIZE to a positive
integer below 100 to cap trace IDs per read before opening a transaction.
Invalid or absent values keep the protocol limit. The managed projector
bisects on source_batch_payload_limit. A multi-trace read returning MySQL
4012 with a live request uses the same signal only after successful rollback.
Single-trace, transaction start and commit errors propagate.
Each retry takes its own repeatable-read snapshot and
publication still checks the generation and source revision.

## Pending revisions and repair sweeps

On the authenticated read-model dirty endpoint, callers may send
`pending_after_trace_id` alongside `after_trace_id`. An empty pending
cursor starts a sweep. The server first looks for valid dirty sources
in this organization and space after the pending cursor. A nonempty
result carries `pending_only: true` and uses the pending cursor for
ordering. The same page limit and capability checks apply.

If that scan is empty, the server runs ordinary discovery from
`after_trace_id` in the same transaction. A missing marker always means
an ordinary page, including on older servers. Advance only the cursor
for the returned page. Periodically omit the pending parameter to
guarantee repair progress under sustained ingestion. Discovery does
not claim sources or replace the publication generation and revision checks.
