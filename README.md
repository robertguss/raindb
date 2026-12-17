# raindb

A crash-safe, single-binary SQL database server speaking the **PostgreSQL v3 wire protocol**, written from scratch in **100% pure [Rain](https://github.com/robertguss/rain)** (`v0.9.1`) with **zero external dependencies**.

- **550 KB** stripped native release binary (`~3.3 MB` idle RSS)
- **5,897 LOC** across 12 Rain modules (`0` code comments, `0` C dependencies, `0` panics)
- Speaks real **`psql`** (`PostgreSQL 16.16`) and **`psycopg`** (`3.3.10`) over TCP
- Verified with **deterministic simulation testing (VOPR)** under `rain sim --sanitize` across OOM, file I/O errors, clock jitter, scheduler interleavings, and mid-write torn-WAL crashes (`400/400` sanitized seeds, `0` corruption, `0` leaks)

## Quick Start

Requires [Rain `v0.9.1+`](https://github.com/robertguss/rain).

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
CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT NOT NULL, score FLOAT, active BOOLEAN);
INSERT INTO users VALUES (1, 'Alice', 95.5, TRUE), (2, 'Bob', 82.0, FALSE), (3, 'Carol', NULL, TRUE);
SELECT id, name, score FROM users WHERE active = TRUE ORDER BY id DESC;
EXPLAIN SELECT * FROM users WHERE id = 2;
```

CLI flags:

```text
--host <ip>                  Bind address (default: 127.0.0.1)
--port <u16>                 TCP port (default: 5432)
--db <path>                  Database file path (default: ./raindb.db; WAL at <path>.wal)
--checkpoint-frames <n>      WAL auto-checkpoint threshold (default: 128)
```

## Architecture

`raindb` puts Rain's core language guarantees to work end-to-end inside a real storage engine:

| Layer | Modules | Rain Features Used |
| :--- | :--- | :--- |
| **Storage & WAL** | `src/types.rain`, `src/crc32.rain`, `src/pager.rain` | 4 KiB `wire(le)` page headers + CRC-32 chained WAL frames; atomic `BEGIN`/`COMMIT`/`ROLLBACK` and crash-safe WAL replay/checkpointing; linear `with ... close` handle cleanup. |
| **B+Tree & Catalog** | `src/btree.rain`, `src/catalog.rain` | Disk-paged 4 KiB B+tree with leaf/internal/root splits, lookups, deletes, ordered scans, and a transactional schema catalog stored in B+tree page 1 (so DDL participates in rollback). |
| **SQL Engine** | `src/sql_lex.rain`, `src/sql_parse.rain`, `src/sql_eval.rain` | Flat `List(ExprNode)` Pratt parser, 3-valued `NULL` logic, checked integer arithmetic (`22012` on division by zero), `LIKE`, `ORDER BY`/`LIMIT`/`OFFSET`, aggregates (`COUNT`, `SUM`, `MIN`, `MAX`, `AVG`), O(log N) primary-key `IndexScan` fast path, and `EXPLAIN`. |
| **PG Wire Server** | `src/pgwire.rain`, `src/server.rain`, `src/main.rain` | `wire(be)` PostgreSQL v3 framing, `Evented` TCP server, dedicated single-owner `db_worker` fiber (`Files` I/O never blocks inside a `when` critical section), `Cown(DbMail)` + `when ... retry` transaction serialization, automatic rollback on client disconnect, and graceful `SIGTERM`/`SIGINT` drain + final checkpoint. |
| **VOPR Simulator** | `src/sim_vopr.rain` | Deterministic multi-crash conservation & ghost-row oracle executed inside `rain sim` with identical engine code. |

## What Deterministic Simulation (`rain sim`) Caught

Before running a single live server test, `rain sim --faults files,clock,oom,sched,crash --shrink` caught and minimized three real storage-engine bugs in `src/pager.rain`:

1. **Post-`fsync` OOM WAL desync** (shrunk from 35 faults to **2 `bytes_grow` faults**): `commit_txn` previously cloned committed pages into the in-memory `committed` map *after* `file_sync_fd(wal)` succeeded. An OOM there returned an error after a durable disk commit and left `wal_end_off`/`wal_last_crc` stale. Fixed by pre-updating a `wal_index` (`pid -> frame_offset`) before `file_write_chunk` with zero-allocation rollback on I/O error, making the post-`fsync` commit path 100% allocation-free.
2. **Post-checkpoint WAL reset gap**: If truncating/re-initializing the WAL header failed transiently after checkpointing, the next commit could write past a zero hole. Fixed by tracking `wal_needs_reset` until `reset_wal_file` durably completes.
3. **`map_get` OOM dirty-cache fallthrough**: `map_get` on `Map(Int, Bytes)` clones bytes and can return OOM; checking `map_has` before `map_get` ensures a dirty page read never silently falls back to stale committed data on OOM.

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

Latest verified Milestone 1 results:

- **Sanitized unit suite (`rain test --sanitize`):** `10/10` modules pass, `0` leaks.
- **VOPR all-faults (`files,clock,oom,sched,crash --rate 1`):** `200/200` seeds pass (`420,786` events, `4,191` injected faults, `0` corruption, `0` overflows, `0` leaks).
- **VOPR high-intensity crash (`files,clock,sched,crash --rate 10`):** `200/200` seeds pass (`50,120` events, `5,006` injected faults, `0` corruption, `0` overflows, `0` leaks).
- **Live sanitized server (`psql 16.16` + `psycopg 3.3.10`):** Full SQL CRUD, B+tree multi-page splits, `EXPLAIN` (`IndexScan` vs `SeqScan`), transactional DDL rollback, SQLSTATE errors (`23505`, `22012`, `42601`, `42P01`, `25P02`), concurrent 2-client `BEGIN` serialization, disconnect rollback, real OS `SIGKILL` crash recovery, and graceful `SIGTERM` exit `rc=0` with `0` leaks.

## Milestone Roadmap

- **Milestone 1 (Complete):** Crash-safe 4 KiB B+tree + CRC-32 WAL, transactional catalog, SQL MVP (`CREATE/DROP TABLE`, `INSERT`, `SELECT`/`WHERE`/`ORDER BY`/`LIMIT`/`OFFSET`/aggregates/`LIKE`, `UPDATE`, `DELETE`, `BEGIN`/`COMMIT`/`ROLLBACK`, `EXPLAIN`, `SHOW TABLES`), PostgreSQL v3 Simple Query server, 200-seed sanitized VOPR.
- **Milestone 2 (Planned):** Secondary B+tree indexes (`CREATE INDEX`), `INNER`/`LEFT JOIN`, `GROUP BY`/`HAVING`, PostgreSQL Extended Query Protocol (`Parse`/`Bind`/`Execute`) for parameterized drivers (`pgbench`, ORMs).
- **Milestone 3 (Planned):** MVCC snapshot isolation, concurrent readers + writer, `VACUUM` page reclamation, and head-to-head `pgbench` / SQLite WAL benchmarks.
