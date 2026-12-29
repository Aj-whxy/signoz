# Native Trace write isolation

The opt-in W1 profile applies to the authenticated SigNoz `POST /v1/traces`
route. It keeps the current gateway acknowledgement asynchronous. A public
HTTP 200 can precede storage, projection and search visibility. Verify native
receipts and database state separately. Logs and metrics retain their own
ingest paths.

## Qualification and cutover

Leave `SIGNOZ_AIVISION_TRACE_W1_ENABLED` unset for the existing pipeline.
For an isolated trial, set it to `true` on **both** the matching Antcollector
and SigNoz builds. Use the same internal key, organization and table prefix.
The gateway must authenticate and stamp organization (unless pinned by the
deployment), Space, user, Agent ID and Agent product. A client attribute
cannot supply a missing stamp. Keep the native endpoint private.

Drain queues and stop all writers before changing profiles. A legacy gateway
can combine multiple requests and send more than the new native envelope.
An old writer, direct SQL import or raw retention job that bypasses these
locks can invalidate the accounting. Do not mix those writers with W1.
Use an isolated prefix or [reconcile the existing dataset](#historical-accounting). Old rows without
verified accounting remain readable, but W1 declines updates to that Trace
with `legacy_trace_capacity_unverified`. No historical backfill runs at startup.

The profile creates two additive tables under the configured prefix and
checks their column types, collation and indexes. Neither table contains
prompt or output text. Keep both in the raw-data backup and restore set.

- `trace_ingest_w1` stores exact ownership, first and last start times,
  accepted ID count, current bytes, write revision and rejected attempts.
- `span_ingest_w1` stores start time, charged bytes and a fingerprint over
  the normalized incoming row. Restoration markers supplied by clients
  are removed before fingerprinting.

Projection maintenance may be suspended or rebuilt independently. Its
source revision can change without a new Span write. The write revision
only advances on a changed committed chunk. Existing deletion gates and
markers still apply. Purging an evidence Span invalidates the affected
Trace accounting conservatively. For rollback, drain and restart the
**same builds** with both flags disabled. A legacy write retires the
affected ledger and requires reconciliation before W1 can extend it again.

## Historical accounting

Use the [offline command](cmd/trace-w1-reconcile/main.go) from the SigNoz
source tree. Initialize the matching W1 schema first, with ingress closed.
The command checks the schema and never creates tables. Select a trusted
historical dataset whose producers stamped identities. Drain all exporters,
stop writers and suspend out-of-band imports and retention before applying.
Keep that fence through the last page. The command does not stop those
processes. Keep the database connection in `SIGNOZ_W1_RECONCILE_DSN`.

```sh
go build -o ./trace-w1-reconcile ./pkg/ingest/cmd/trace-w1-reconcile
./trace-w1-reconcile -prefix "$PREFIX" -org "$ORG" -space "$SPACE" -limit 20
./trace-w1-reconcile -prefix "$PREFIX" -org "$ORG" -space "$SPACE" -limit 20 -apply
```

The first command after the build previews one page without acquiring
write locks. The second verifies it again and commits each eligible Trace
separately. For the next page supply `-after "$CURSOR"` from `nextAfter`
with the same scope. The page limit is 1 to 100. Each Trace gets up to
10 seconds. On an error inspect the failed IDs and retry the same page.
The cursor advances only past attempted IDs. A successful exit can still
include skipped items. Inspect every state before allowing updates.

- `eligible` and `applied` identify verified balances. `existing` means a
  directory row already exists. This operation does not audit or repair
  existing ledgers. `orphan_facts` needs a separate integrity check.
- Missing or conflicting trusted attributes, invalid IDs, conflicting
  ownership and deletion gates or markers block publication. Use
  `-pinned-org` only when that organization was pinned by the original
  writer. It cannot override an explicit conflicting organization.
- The scan reads lengths and bounded identity metadata. It skips more than
  100,000 Spans, resource attributes above 64 KiB per Span or estimated
  metadata above 64 MiB per Trace. The raw body stays in the database.
  The command never rewrites source revisions or publishes a rich summary.
- Historical rows have no trustworthy pre-projection fingerprint. A reserved
  non-hex marker distinguishes them from SHA-256 values. An equal-size
  candidate requires an exact stored-column comparison after media
  projection. An identical replay keeps the revision stable. The first
  changed write records the regular digest. A balance above 128 MiB may
  shrink in steps. Growth beyond the limit is still refused.

## Admission and outcomes

| Scope | Limit or result |
|---|---|
| Gateway native export | Up to 4 MiB of uncompressed protobuf and 256 Spans per queue entry, preserving input request boundaries |
| Native envelope | Up to 8 MiB of identity-encoded JSON or protobuf, or the configured smaller limit. See [structural preflight](trace_w1_preflight.go). |
| Native pressure | Two admitted deliveries per process, 100 ms admission wait, 30 s work deadline |
| One Span | Up to 2 MiB canonical protobuf including resource and scope, 1 MiB per compact JSON attribute value and 4 MiB normalized row. See [field validation](trace_w1_plan.go). |
| Transaction | One Trace, up to 256 Spans and 16 MiB of normalized rows. Media and evidence writes with side effects use separate rollback boundaries. |
| Current Trace | Up to 128 MiB and 100,000 Span IDs. Replacements remove the old contribution. A known over-limit balance may shrink. |

Bytes include variable-width columns and the duplicate payload, measured
after [media projection](TRACE_MEDIA.md) for stored rows. A separate 4 MiB
check also applies to the mapped input before projection. The counter excludes
physical indexes, separate media tables, projections and transport framing.
A database packet must accommodate the statement and each bound value.
Attachments and original fields above 7.5 MiB use transactional appends.
Verify packet limits and statement timeouts on the selected engine.
This storage path does not raise the gateway or W1 envelope limits.

The native endpoint returns OTLP partial success with bounded reason counts
for terminal item rejections. Conflicting versions of one ID within a request
are rejected together. Matching the current accepted value is a no-op.
A changed value follows last successful arrival order. Replaying an earlier
value after another change can replace it again. A rejected growth can fit
after a later shrink.

Accepted data and accounting commit together. Known rejection counts
accompany the next changed chunk. A remaining rejection-only count updates
an existing, owner-matched row separately and can be lost on interruption.
It counts delivery attempts, including retries. A rejected-only new Trace
does not create a synthetic directory. Only an opted-in, unfiltered Agent list sorted by time can use a verified
directory entry when compact summarization has exceeded capacity. The
source and ledger must agree on scope and time bounds. A directory entry
never asserts execution status, search matches or body availability.

An unparseable or over-budget envelope fails as a unit. Admission pressure
returns 429. A storage failure returns 503 with retry guidance even when
other chunks have committed. Inspect the database after replay. The receipt
does not establish a persistent producer sequence or exactly-once transport.

## Opt-in replay protection

Set `SIGNOZ_AIVISION_TRACE_RETRY_ENABLED=true` on **both** matching builds in
an isolated trial. It is independent of W1. An empty setting or `false`
keeps it off. Other values fail startup. Install the receiver first. Drain
all older queue entries and avoid concurrent writers that bypass the ledger.
No rows written before activation are backfilled into the receipt history.

The Collector queues independent Trace IDs separately within one trusted
scope. An HTTP 503 remains retryable. The fallback for ambiguous identities,
shared log UIDs or excessive duplicated headers can still retry a whole
scope. The receiver protects both replay paths. It compares the complete
normalized row including trusted identity and signal before media projection.
This ignores incoming restoration markers. Batch composition, JSON versus
protobuf encoding and record order do not enter the receipt key for stable
OTLP identities. Legacy position-derived IDs require stable positions.

The receiver creates `<prefix>_otlp_applied_versions` on activation. It stores
a signal discriminator and a 32-byte digest, with one primary key per accepted
version and no raw identifiers or content. Lookups and inserts use at most
200 keys per statement. Deletion and provenance checks precede replay
filtering. If an upsert key is blocked, all versions of that key in the
envelope wait together. Other keys can commit. An accepted version and its
raw write, revision and derived write effects share one transaction. A replay
does not dirty projections or restore an older accepted version. A database
uniqueness race rolls back and returns a retryable error. Rejection counts
still describe attempts. OTLP acceptance at the gateway remains asynchronous.

The history has no automatic expiry, even on raw deletion. It is a replay
tombstone without a reverse mapping. Budget the primary key, table overhead
and replication per distinct version. Validate growth and retention policy
before rollout. Do not prune history with older requests in flight. Disabling
the option removes replay protection even if the table remains. The ledger
cannot order distinct versions that have never committed, recover lost
queue contents or distinguish a deliberate byte-identical restoration from
a delayed retry. Use a new version attribute for an intentional restoration.
Metrics do not use this table.

## Diagnosis admission

The writer reservation adds a nullable `trace_ids` field. An authenticated
writer can submit up to 1,000 canonical IDs covering all inputs. Only complete,
current, exclusively owned selections qualify for disjoint admission. Null,
malformed or unproven scopes remain broad. A released writer cannot be
reactivated. The active command's state carries the full requested ID set,
including absent IDs. Check the request identity, phase and source identities
before narrowing another service's fence. Writers and commands serialize
their admission under the Agent lock in either arrival order.

## Verification

Run from the SigNoz repository root. Use a dedicated disposable database
in `SIGNOZ_TEST_OCEANBASE_DSN` or `SIGNOZ_TEST_SEEKDB_DSN` for the second
command. Integration tests create and drop tables with unique test prefixes.

```sh
go test -count=1 ./pkg/ingest ./pkg/http/middleware ./pkg/apiserver/signozapiserver
go test -count=1 ./pkg/ingest -run '^TestOceanBase(W1|RetryIsolation|RetryAfterW1Throttle|TraceDeletionWriterIsolation|ScopedDeletionEnvelope)' -v
```
