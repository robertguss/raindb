# raindb

A crash-safe, single-binary SQL database server speaking the **PostgreSQL v3 wire protocol** (Simple **and** Extended Query), written from scratch in **100% pure [Rain](https://github.com/robertguss/rain)** (`v0.9.1`) with **zero external dependencies**.

- **864 KB** stripped native release binary (`~3.4 MB` idle RSS)
- **8,769 LOC** across 13 Rain modules (`0` code comments, `0` C dependencies, `0` panics)
- Speaks real **`psql 16.16`**, **`psycopg 3.3.10`** (including parameterized & `prepare=True` Extended Query), and **`pgbench 16.16`** (`-M extended` at **746 TPS** and `-M prepared` at **773 TPS** with durable per-commit `fsync` WAL!)
- Verified with **deterministic simulation testing (VOPR)** under `rain sim --sanitize` across OOM, file I/O errors, clock jitter, scheduler interleavings, and mid-write torn-WAL crashes (`400/400` sanitized seeds covering both table and secondary B+tree indexes, `0` corruption, `0` leaks)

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
CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT NOT NULL, email TEXT, dept TEXT, salary INTEGER);
CREATE UNIQUE INDEX idx_users_email ON users (email);
INSERT INTO users VALUES (1, 'Alice', 'alice@rain.dev', 'eng', 150), (2, 'Bob', 'bob@rain.dev', 'eng', 130);
EXPLAIN SELECT id, name FROM users WHERE email = 'bob@rain.dev';
SELECT dept, COUNT(*) AS cnt, SUM(salary) AS total FROM users GROUP BY dept HAVING COUNT(*) >= 2 ORDER BY total DESC;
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
| **B+Tree, Catalog, & Indexes** | `src/btree.rain`, `src/catalog.rain`, `src/sec_index.rain` | Disk-paged 4 KiB B+tree with leaf/internal/root splits, lookups, deletes, ordered scans, transactional table & secondary index catalog in page 1 (DDL & `CREATE/DROP INDEX` participate in `ROLLBACK`), and `UNIQUE` secondary index enforcement. |
| **SQL Engine** | `src/sql_lex.rain`, `src/sql_parse.rain`, `src/sql_eval.rain` | Flat `List(ExprNode)` Pratt parser, `$1..$N` parameters, `INNER`/`LEFT JOIN` with table aliases & qualified `t.col` columns, `GROUP BY`/`HAVING`, 3-valued `NULL` logic, checked arithmetic (`22012`), `LIKE`, `ORDER BY`/`LIMIT`/`OFFSET`, PK & secondary `IndexScan` planner, `EXPLAIN`, `SHOW TABLES`, `SHOW INDEXES`, `DEALLOCATE`. |
| **PG Wire Server** | `src/pgwire.rain`, `src/server.rain`, `src/main.rain` | `wire(be)` PostgreSQL v3 Simple + Extended Query (`Parse`/`Bind`/`Describe`/`Execute`/`Close`/`Flush`/`Sync`), `Evented` TCP server, single-owner `db_worker` fiber (`Files` I/O isolated from `when` critical sections), `Cown(DbMail)` + `when ... retry` transaction serialization, disconnect rollback, and `SIGTERM`/`SIGINT` drain + checkpoint. |
| **VOPR Simulator** | `src/sim_vopr.rain` | Deterministic multi-crash conservation, ghost-row, and secondary-index consistency oracle executed inside `rain sim` against the identical engine code. |

## Real Bugs Caught by Simulation & Live Protocol Testing

1. **Post-`fsync` OOM WAL desync (`rain sim --shrink` minimized 35 faults → 2 `bytes_grow` faults):** `commit_txn` previously cloned committed pages into the in-memory `committed` map *after* `file_sync_fd(wal)` succeeded. Fixed by pre-updating `wal_index` (`pid -> frame_offset`) before `file_write_chunk` with zero-allocation rollback on I/O error, making post-`fsync` commit 100% allocation-free.
2. **Post-checkpoint WAL reset gap (`rain sim`):** Added `wal_needs_reset` tracking so transient truncation/header-write failure after checkpoint is retried before any subsequent commit.
3. **`map_get` OOM dirty-cache fallthrough (`rain sim`):** Checked `map_has` before `map_get` so an OOM during a dirty page read never silently falls back to stale committed data.
4. **Concurrent mailbox `txn_owner` race (`pgbench -c 2 -M prepared`):** Under zero-latency concurrent clients, a second client could enqueue a request after `db_worker` popped `mail_c.req` and before `db_worker` published the updated `mail_c.txn_owner`. Fixed with an atomic `worker_busy` guard inside `Cown(DbMail)`.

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

Latest verified Milestone 2 results:

- **Sanitized unit suite (`rain test --sanitize`):** `11/11` modules pass, `0` leaks.
- **VOPR all-faults (`files,clock,oom,sched,crash --rate 1`):** `200/200` seeds pass (`440,051` events, `4,374` injected faults, `0` corruption, `0` overflows, `0` leaks).
- **VOPR high-intensity crash (`files,clock,sched,crash --rate 10`):** `200/200` seeds pass (`47,689` events, `4,753` injected faults, `0` corruption, `0` overflows, `0` leaks).
- **Live sanitized server (`psql 16.16` + `psycopg 3.3.10` + `pgbench 16.16`):** Extended Query (`prepare=True`, `$1..$N`, `NULL` binding, `DEALLOCATE`), transactional secondary B+tree indexes (`CREATE UNIQUE INDEX`, `SHOW INDEXES`, `EXPLAIN IndexScan using idx`, `23505`, `ROLLBACK`), `INNER`/`LEFT JOIN`, `GROUP BY`/`HAVING`, real OS `SIGKILL` crash recovery, graceful `SIGTERM` exit `rc=0` with `0` leaks, and concurrent `-c 2` `pgbench` (**746 TPS** `-M extended`, **773 TPS** `-M prepared`).

## Milestone Roadmap

- **Milestone 1 (Complete):** Crash-safe 4 KiB B+tree + CRC-32 WAL, transactional catalog, SQL MVP, PostgreSQL v3 Simple Query server, 200-seed sanitized VOPR.
- **Milestone 2 (Complete):** PostgreSQL Extended Query Protocol (`Parse`/`Bind`/`Describe`/`Execute`/`Close`/`Flush`/`Sync`, `$1..$N`, `DEALLOCATE`), transactional secondary B+tree indexes (`CREATE [UNIQUE] INDEX`, `DROP INDEX`, `SHOW INDEXES`, planner `IndexScan`), `INNER`/`LEFT JOIN`, `GROUP BY`/`HAVING`, `pgbench -M extended`/`-M prepared` verification, and secondary-index VOPR.
- **Milestone 3 (Planned):** MVCC snapshot isolation, concurrent readers + writer, `VACUUM` page reclamation, and head-to-head `pgbench` / SQLite WAL benchmarks.
