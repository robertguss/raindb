# raindb

A crash-safe, single-binary SQL database server speaking the **PostgreSQL v3 wire protocol** (Simple **and** Extended Query) with **MVCC page-level snapshot isolation**, **transactional secondary B+tree indexes**, and **`VACUUM` physical compaction**, written from scratch in **100% pure [Rain](https://github.com/robertguss/rain)** (`v0.9.1`) with **zero external dependencies**.

- **913 KB** stripped native release binary (**3.4 MB** idle RSS, **8.2 ms** cold start)
- **9,483 LOC** across 13 Rain modules (`0` code comments, `0` C dependencies, `0` panics)
- Speaks real **`psql 16.16`**, **`psycopg 3.3.10`** (`prepare=True` / parameterized Extended Query), and **`pgbench 16.16`** (`-M extended` and `-M prepared`)
- **MVCC snapshot isolation:** non-blocking concurrent readers alongside an active writer, repeatable-read snapshots across concurrent commits, and `SQLSTATE 40001` write-conflict detection on stale snapshots
- Verified with **deterministic simulation testing (VOPR)** under `rain sim --sanitize` across OOM, file I/O errors, clock jitter, scheduler interleavings, and mid-write torn-WAL crashes (`400/400` sanitized seeds covering table B+trees, secondary B+tree indexes, and MVCC snapshots, `0` corruption, `0` leaks)

## Quick Start

### Install via Homebrew (macOS Apple Silicon & Linux)

```bash
brew install robertguss/tap/raindb
raindb --version
raindb --host 127.0.0.1 --port 5432 --db /tmp/demo.db
```

Or download prebuilt tarballs from the [Releases](https://github.com/robertguss/raindb/releases/tag/v0.1.0) page, or build from source with [Rain `v0.9.1+`](https://github.com/robertguss/rain):

```bash
rain build --release -o /tmp/raindb
/tmp/raindb --host 127.0.0.1 --port 5432 --db /tmp/demo.db
```

In another terminal, connect with standard `psql`:

```bash
psql -h 127.0.0.1 -p 5432 -U rain -d raindb
```

```sql
SELECT version();
CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT NOT NULL, email TEXT, dept TEXT, salary INTEGER);
CREATE UNIQUE INDEX idx_users_email ON users (email);
INSERT INTO users VALUES (1, 'Alice', 'alice@rain.dev', 'eng', 150), (2, 'Bob', 'bob@rain.dev', 'eng', 130);
EXPLAIN SELECT id, name FROM users WHERE email = 'bob@rain.dev';
SELECT dept, COUNT(*) AS cnt, SUM(salary) AS total FROM users GROUP BY dept HAVING COUNT(*) >= 2 ORDER BY total DESC;
VACUUM;
```

CLI flags:

```text
--host <ip>                  Bind address (default: 127.0.0.1)
--port <u16>                 TCP port (default: 5432)
--db <path>                  Database file path (default: ./raindb.db; WAL at <path>.wal)
--checkpoint-frames <n>      WAL auto-checkpoint threshold (default: 128)
```

## Head-to-Head Benchmark (`raindb` vs `PostgreSQL 16.16` vs `SQLite 3 WAL`)

Measured on the same Linux x86_64 machine against identical 1,000-row datasets (`accounts` with integer PK + `UNIQUE` secondary index on `email`) and full `fsync` durability (`raindb` WAL `fsync`, PostgreSQL `fsync=on` + `synchronous_commit=on`, SQLite `journal_mode=WAL` + `synchronous=FULL`):

| Workload / Metric | `raindb` (pure Rain, TCP) | `PostgreSQL 16.16` (TCP) | `SQLite 3 WAL` (in-process lib) |
| :--- | ---: | ---: | ---: |
| **Release binary size** | **913 KB** (`11.3×` smaller) | 10,305 KB | embedded lib |
| **Idle RSS** | **3.4 MB** (`19.5×` smaller) | 66.8 MB | embedded lib |
| **Cold startup to TCP ready** | **8.2 ms** (`2.6×` faster) | 21.2 ms | N/A |
| **PK point lookup (`psycopg` prepared, `2k` queries)** | **12,039 q/s** (`52%` of PG16) | 23,159 q/s | 323,895 q/s |
| **Secondary index lookup (`psycopg` prepared, `2k` queries)** | **12,250 q/s** (`59%` of PG16) | 20,781 q/s | 286,243 q/s |
| **Concurrent read-only (`pgbench -c 4 -t 250 -M prepared`)** | **19,524 TPS** | 74,493 TPS | — |
| **Durable `fsync` OLTP (`pgbench -c 4 -t 100 -M prepared`)** | **677 TPS** | 4,854 TPS | 1,233 TPS (`-c 1`) |

Notes for fair comparison: SQLite runs in-process without TCP or wire framing; PostgreSQL 16 uses multi-process shared buffers and group commit across concurrent writers, while `raindb` commits each write transaction with an individual `fsync` on a single writer fiber.

## Architecture

`raindb` puts Rain's core language guarantees to work end-to-end inside a real storage engine:

| Layer | Modules | Rain Features Used |
| :--- | :--- | :--- |
| **Storage, WAL, MVCC, & VACUUM** | `src/types.rain`, `src/crc32.rain`, `src/pager.rain` | 4 KiB `wire(le)` page headers + CRC-32 chained WAL frames; page-level MVCC version history (`commit_seq`, pinned snapshots, pre-`fsync` page archiving, automatic GC on unpin); `VACUUM` physical compaction; linear `with ... close` handle cleanup. |
| **B+Tree, Catalog, & Indexes** | `src/btree.rain`, `src/catalog.rain`, `src/sec_index.rain` | Disk-paged 4 KiB B+tree with leaf/internal/root splits, lookups, deletes, ordered scans, transactional table & secondary index catalog in page 1 (DDL & `CREATE/DROP INDEX` participate in `ROLLBACK`), and `UNIQUE` secondary index enforcement. |
| **SQL Engine** | `src/sql_lex.rain`, `src/sql_parse.rain`, `src/sql_eval.rain` | Flat `List(ExprNode)` Pratt parser, `$1..$N` parameters, `INNER`/`LEFT JOIN` with table aliases & qualified `t.col` columns, `GROUP BY`/`HAVING`, 3-valued `NULL` logic, checked arithmetic (`22012`), `LIKE`, `ORDER BY`/`LIMIT`/`OFFSET`, PK & secondary `IndexScan` planner, `EXPLAIN`, `SHOW TABLES`, `SHOW INDEXES`, `DEALLOCATE`, `VACUUM`. |
| **PG Wire Server** | `src/pgwire.rain`, `src/server.rain`, `src/main.rain` | `wire(be)` PostgreSQL v3 Simple + Extended Query (`Parse`/`Bind`/`Describe`/`Execute`/`Close`/`Flush`/`Sync`), `Evented` TCP server, single-owner `db_worker` fiber (`Files` I/O isolated from `when` critical sections), non-blocking MVCC readers + serialized writers via `Cown(DbMail)` `when ... retry`, `40001` stale-snapshot write conflict detection, disconnect rollback, and `SIGTERM`/`SIGINT` drain + checkpoint. |
| **VOPR Simulator** | `src/sim_vopr.rain` | Deterministic multi-crash conservation, ghost-row, secondary-index, and MVCC snapshot isolation oracle executed inside `rain sim` against the identical engine code. |

## Real Bugs Caught by Simulation & Live Protocol Testing

1. **Post-`fsync` OOM WAL desync (`rain sim --shrink` minimized 35 faults → 2 `bytes_grow` faults):** `commit_txn` previously cloned committed pages into the in-memory `committed` map *after* `file_sync_fd(wal)` succeeded. Fixed by pre-updating `wal_index` (`pid -> frame_offset`) before `file_write_chunk` with zero-allocation rollback on I/O error, making post-`fsync` commit 100% allocation-free.
2. **Post-checkpoint WAL reset gap (`rain sim`):** Added `wal_needs_reset` tracking so transient truncation/header-write failure after checkpoint is retried before any subsequent commit.
3. **`map_get` OOM dirty-cache fallthrough (`rain sim`):** Checked `map_has` before `map_get` so an OOM during a dirty page read never silently falls back to stale committed data.
4. **Concurrent mailbox `txn_owner` race (`pgbench -c 2 -M prepared`):** Under zero-latency concurrent clients, a second client could enqueue a request after `db_worker` popped `mail_c.req` and before `db_worker` published the updated `writer_cid`. Fixed with an atomic `worker_busy` guard inside `Cown(DbMail)`.

## Verification

Every check runs locally with ASan, UBSan, and Rain's runtime leak detector (`RAIN_CHECK_LEAKS=1`):

```bash
rain format --check --forbid-comments src/

RAIN_CHECK_LEAKS=1 ASAN_OPTIONS=detect_leaks=1 UBSAN_OPTIONS=halt_on_error=1 \
  rain test --sanitize

RAIN_CHECK_LEAKS=1 UBSAN_OPTIONS=halt_on_error=1 \
  rain sim --jobs 8 --seeds 200 --faults files,clock,oom,sched,crash --rate 1 --sanitize --json src/sim_vopr.rain

RAIN_CHECK_LEAKS=1 UBSAN_OPTIONS=halt_on_error=1 \
  rain sim --jobs 8 --seeds 200 --faults files,clock,sched,crash --rate 10 --sanitize --json src/sim_vopr.rain
```

Latest verified Milestone 3 results:

- **Sanitized unit suite (`rain test --sanitize`):** `11/11` modules pass, `0` leaks.
- **VOPR all-faults (`files,clock,oom,sched,crash --rate 1`):** `200/200` seeds pass (`451,249` events, `4,481` injected faults, `0` corruption, `0` overflows, `0` leaks).
- **VOPR high-intensity crash (`files,clock,sched,crash --rate 10`):** `200/200` seeds pass (`47,689` events, `4,753` injected faults, `0` corruption, `0` overflows, `0` leaks).
- **Live sanitized server (`psql 16.16` + `psycopg 3.3.10` + `pgbench 16.16`):** Non-blocking MVCC readers alongside open writer (`2.38 ms` read latency), repeatable-read snapshot isolation across concurrent commit, `40001` write-conflict detection on stale snapshots, `VACUUM` shrinking `.db` file by `89.5%` (`155,648 B → 16,384 B`) with secondary indexes preserved across restart, real OS `SIGKILL` crash recovery, and graceful `SIGTERM` exit `rc=0` with `0` leaks.

## Milestones

- **Milestone 1 (Complete):** Crash-safe 4 KiB B+tree + CRC-32 WAL, transactional catalog, SQL MVP, PostgreSQL v3 Simple Query server, 200-seed sanitized VOPR.
- **Milestone 2 (Complete):** PostgreSQL Extended Query Protocol (`Parse`/`Bind`/`Describe`/`Execute`/`Close`/`Flush`/`Sync`, `$1..$N`, `DEALLOCATE`), transactional secondary B+tree indexes (`CREATE [UNIQUE] INDEX`, `DROP INDEX`, `SHOW INDEXES`, planner `IndexScan`), `INNER`/`LEFT JOIN`, `GROUP BY`/`HAVING`, and `pgbench` verification.
- **Milestone 3 (Complete):** Page-level MVCC snapshot isolation (non-blocking concurrent readers + writer, `40001` conflict detection), `VACUUM` physical page compaction, MVCC+index VOPR (`400/400` sanitized seeds), and head-to-head benchmarks against PostgreSQL 16.16 and SQLite 3 WAL.
