## How query is handled (Postgres example)
[Source](https://www.postgresql.org/docs/10/query-path.html)

Connection, parsing, rewriting, planner/optimizer, execution:
1. Connection - client connects to server and blocks for response, server holds process per user
2. Parsing - query is parsed and query tree is built
3. Rewriting - query is rewrote according to rules. I guess some predefined rules are applied, ones that transform a query to equivalent one (at least [SQLite does that](https://www.sqlite.org/optoverview.html#where_clause_analysis)). More importantly, [user-defined rules](https://www.postgresql.org/docs/10/rules.html) are applied. They are used to implement views, they can change query semantics (e.g. by implementing soft deletion).
4. Planning - planner considers all possibilities for small number of joins, above certain number of joins (default 12), a [genetic algorithm is used](https://www.postgresql.org/docs/11/geqo.html) to choose query plan.
5. Execution - execution plan is a tree, each node is called recursively and returns only as much as the parent node pulls (that allows returnig partial results early).

## Joins 
There are 3 main join algorithms: nested loop, hash and merge:
1. Nested loop. DB takes two relations (tables) and for every element of the right (?) relation iterates over the left relation. Complexity N*M, it's OK if the left relation is small. It enables pipelining - returning early results without loading everything to memory. Improvements - block nested loop, loading records in batches not one by one. The only algorithm available in [SQLite](https://www.sqlite.org/optoverview.html#joins) and [MySQL (!)](https://dev.mysql.com/doc/refman/5.7/en/nested-loop-joins.html). 
2. Hash join. DB takes one relation and creates a hash mapping the join column to rest of the columns. There is overhead related to building the hash, also it requires more mem than nested loop. It cannot be (fully?) pipelined - the hash must be built first. Fast for joining big relations
3. Merge join. If two relations are sorted, this algorithms goes through both of them row by row in a manner similar to merge sort. Fast if relations are already sorted, can be pipelined.

## Indexes

### B-tree indexes

Both B-trees (balanced trees) for searching and linked lists (for sequential/range access). Search complexity log(N) where N is number of rows indexed. 

In multi-column indexes, order of column is important - leading columns cannot be skipped, also orer is important in index/heap access for predicates [book chapter](https://use-the-index-luke.com/sql/where-clause/the-equals-operator/concatenated-keys). 

Indexes can contain additional columns to suppport index-only scans. In [Postgres](https://www.postgresql.org/docs/11/indexes-index-only-scans.html) it's done with `INCLUDE`.

[In InnoDB everything is a B-tree index](https://blog.jcole.us/2013/01/07/the-physical-structure-of-innodb-index-pages/)

### Postgres
* B-tree
* GIN - general inverted index, implemented with b-trees, used for full text search
* GiST 
* [BRIN](https://www.postgresql.org/docs/11/brin-intro.html) - marks block range (consecutive pages) that fulfills a condition, useful if similar values are grouped in the table (e.g. sales events stored by date), may be good solution to speedup full-table scans of big tables.

Read more:
* https://www.postgresql.org/docs/11/indexes.html
* https://postgrespro.com/blog/pgsql/3994098 and next ones

### Why is my index not used?
* incorrect column order
* conflicting conditions in multicolumn index (e.g. one column ordered as index is and another reverse)
* function used in query
* index requires filter access to the table (that is slow if many rows are required to fetch), in general - range access to table with fetching multiple rows may be slower than full table scan, because it's random and full scan is sequential


## Read-optimized vs write-optimized data structures

B-trees are updated in-place and they're read optimized. LSM trees are immutable - writes are appended to the end of the file. As a result writes are fast, but reads require merging records.

* https://rkenmi.com/posts/b-trees-vs-lsm-trees
* Benchmarks by WiredTiger (MongoDB storage engine) that provides both: https://github.com/wiredtiger/wiredtiger/wiki/Btree-vs-LSM 
* https://www.youtube.com/watch?v=wxcCHvQeZ-U
* RUM conjecture - there are 3 areas of optimization in DB development: Read, Update and Memory (storage), when you optimize 2 of them, the third suffers http://daslab.seas.harvard.edu/rum-conjecture/

## Transactions

ARIES -  Algorithms for Recovery and Isolation Exploiting Semantics, enhanced WAL

## Postgres advisory lock

http://shiroyasha.io/advisory-locks-and-how-to-use-them.html

You lock a number (or a pair of numbers) in the database at session or transaction level. Your app needs to provide those numbers and semantics of the lock. Using that you have a reliable lock in your application without locking a table/record for writing in other places in the app. 

It's not compatible with connection pooling via PGBouncer (at least the session-level locks)
* https://github.com/ClosureTree/with_advisory_lock/issues/43
* https://www.pgbouncer.org/features.html

## Postgres add column with default

Before Postgres 11, `ALTER TABLE ADD COLUMN count bigint DEFAULT 0` caused table-lock, because table rewrite was needed to set the default value. Now it's done without the lock (default is stored in table metadata).

* https://brandur.org/postgres-default


## Timezones

### Postgres

* Postgres has two types for timestamps - `timestamp` and `timemestamp with timezone` aka `timstampz`. What is surprising, `timestamp with timezone` doesn't store timezone information. Timezone is added on read, basing on a setting at database/session/query level. 
* The reasoning behind this choice is that `timestampz` stores point in time, so it doesn't need a timezone. 
* Timezone is not the same as offset. -0500 may mean different timezones with different rules of daylight saving time. Storing an offset is not enough to have reliable time calculations (because they depend on timezones) and storing a timezone is hard, because they change often and the DB engine would have to update TZ info.
* Converting `timestampz` to a given timezone with `timezone()` is not immutable, so one cannot build an index on this. Converting `timestamp` to date is indexable, but using this index [may require some tricks](https://gist.github.com/cobusc/5875282)

#### Links
* https://www.depesz.com/2014/04/04/how-to-deal-with-timestamps/ (must read)
* https://www.postgresql.org/message-id/flat/BAY178-W3669708526DF1D0A97C3BAC4DA0%40phx.gbl discussion on postgres mailing list explaining timezone design decisions
* https://phili.pe/posts/timestamps-and-time-zones-in-postgresql/ in Rails context
* http://blog.untrod.com/2016/08/actually-understanding-timezones-in-postgresql.html
* https://news.ycombinator.com/item?id=19532090
* Stackoverflow:
  * https://stackoverflow.com/questions/9571392/ignoring-time-zones-altogether-in-rails-and-postgresql/9576170#9576170
  https://stackoverflow.com/questions/20274925/preserve-timezone-in-postgresql-timestamptz-type
* https://www.postgresql.org/message-id/flat/26503.1083890514%40sss.pgh.pa.us#d81d9a6ceb01c747c1585bafeb72c672

## Heap vs clustered index

* clustered index is used by default in MySQL (tables are structured as btrees) and in MS SQL (yet in this case it can be disabled)
* heap is used in postgres - data is stored on pages at random, at available space
* clustered index is good for a lot of ranged scans and fragmented tables (with a lot of deletes)
* heap is good for table with a lot of appends if the clustered key is sequential - because clustered index will route all writes to a single page; also heap is cheaper if table is accessed through a secondary index - when a secondary index points to the primary index, there are additional hops and disk reads

http://kejser.org/clustered-indexes-vs-heaps/

## MVCC
* http://rhaas.blogspot.com/2018/01/do-or-undo-there-is-no-vacuum.html
* http://rhaas.blogspot.com/2017/12/mvcc-and-vacuum.html
* http://amitkapila16.blogspot.com/2015/03/different-approaches-for-mvcc-used-in.html
* https://www.cs.cmu.edu/~pavlo/blog/2023/04/the-part-of-postgresql-we-hate-the-most.html

## Consistency, isolation, determinism

* Isolation says how two concurrent transactions can interfere, if they can see data changed by the other one etc.
* Consistency (in CAP-like the sense) says when two non-concurrent tranasaction see changed by the other one, when changes become visible
* _serializable_ isolation doesn't mean that transactions will be processed like in  a deterministic order, but like in _some_ order
* deterministic databases give the same result for given input, there are no non-deterministic factors like race conditions or deadlocks; once replicas agree on an order of input transactions, they can process them independently; it gives gains, because WAL and concurrency coordination are not requited; a parallel to application patterns - it's like command sourcing vs event sourcing

* https://dbmsmusings.blogspot.com/2019/06/correctness-anomalies-under.html
* http://dbmsmusings.blogspot.com/2019/07/overview-of-consistency-levels-in.html
* http://dbmsmusings.blogspot.com/2019/08/an-explanation-of-difference-between.html
* https://fauna.com/blog/demystifying-database-systems-introduction-to-consistency-levels
* http://www.cs.umd.edu/~abadi/papers/abadi-cacm2018.pdf

## CMU Database Group Seminars

### [Databaseology 2015](https://www.youtube.com/playlist?list=PLSE8ODhjZXjakeQR57ZdN5slUu2oPUr1Y) - embedded databases
* [Wired Tiger](https://www.youtube.com/watch?v=GkgDDs9EJUw&list=PLSE8ODhjZXjakeQR57ZdN5slUu2oPUr1Y&index=2&t=0s) - gains comparing to mmap2 (twice less storage required), indices not stored on disk; Btress or LSM (as a forest of BTrees); (almost?) no locks
* [SQLite](https://www.youtube.com/watch?v=gpxnbly9bz4&list=PLSE8ODhjZXjakeQR57ZdN5slUu2oPUr1Y&index=3&t=0s)
  * huge BLOBS; used by Illustrator to store thumbnails
  * by default no durablity guarantees
  * competing for `fopen` not with RDBMSes
  * important part - frontend: SQL processing, query planning, not the backend (storage)
  * decoupled, parts can be easily replaced (see BerkeleyDB)
  * used in some small devices instead of filesystem
* [LMDB](https://www.youtube.com/watch?v=tEa5sAh-kVk&list=PLSE8ODhjZXjakeQR57ZdN5slUu2oPUr1Y&index=4&t=3037s) 
  * replaced BerkeleyDB in LDAP
  * memory-mapped reads
  * explained why memory-mapped writes are a bad idea (crash in the middle of the flush)
* [RocksDB](https://www.youtube.com/watch?v=jGCv4r8CJEI&list=PLSE8ODhjZXjakeQR57ZdN5slUu2oPUr1Y&index=5&t=0s)
  * LSM, 
  * based on LevelDB, main changes - parallel compression, no mmaping
  * backend for mysql or mongodb (twice less space than wired tiger)
* [SQL Anywhere](https://www.youtube.com/watch?v=DUuz1dZPyOw&list=PLSE8ODhjZXjakeQR57ZdN5slUu2oPUr1Y&index=6&t=876s)
* [BerkeleyDB](https://www.youtube.com/watch?v=HO9UKYomI7c&list=PLSE8ODhjZXjakeQR57ZdN5slUu2oPUr1Y&index=7&t=0s)
  * read/write locks
  * huge blobs owing to linked records
  * BTrees
  * can be used as a backend for SQLite (Oracle does it)

## Database components
* https://github.com/greenplum-db/gporca  A modular query optimizer for big data (C++)
* https://github.com/apache/calcite database components, but without storage (java)

## Links 

* Must read: http://coding-geek.com/how-databases-work/
* Architecture of a Database System (Berkeley, 2007) http://db.cs.berkeley.edu/papers/fntdb07-architecture.pdf
* InnoDB internals explained: https://blog.jcole.us/innodb/
* Book about indexes: https://use-the-index-luke.com/sql/table-of-contents (really good first chapter explaining how B-Tree index works, some good advices later).
* SQLite optimizer https://www.sqlite.org/optoverview.html
* Uber postgres to mysql migration: 
  * response https://use-the-index-luke.com/blog/2016-07-29/on-ubers-choice-of-databases
* https://www.depesz.com/tag/unexplainable/ postgres explain explained
* https://medium.com/@kousiknath/data-structures-database-storage-internals-1f5ed3619d43
* https://queue.acm.org/detail.cfm?id=1563874 - what is "Big data" what can do wrong
* https://queue.acm.org/detail.cfm?id=2696453 - chose DB based on required access model

## Postgres Internals and handling large tables
* https://boringsql.com/visualizers/ -> nice database visualisations
* Heap page layout: 
  * https://www.interdb.jp/pg/pgsql01/03.html
  * https://levelup.gitconnected.com/postgresql-deep-dive-the-anatomy-of-disk-file-and-page-layout-part-2-9b6fb7ede383
  * https://boringsql.com/posts/inside-the-8kb-page/
  * https://medium.com/@pranavt84/postgresql-page-structure-a-deep-dive-e82094a613de
  * https://en.wikibooks.org/wiki/PostgreSQL/Page_Layout
* HOT 
  * https://www.interdb.jp/pg/pgsql07/01.html
  * https://dev.to/mongodb/no-hot-updates-on-jsonb-13k7
* BTrees
  * https://www.postgresql.fastware.com/pzone/2025-01-understanding-the-mechanics-of-postgresql-b-tree-indexes
  * https://habr.com/en/companies/postgrespro/articles/443284/
  * https://postgrespro.com/blog/pgsql/4161516
* autovacuum
  * https://percona.community/blog/2026/07/01/postgresql-autovacuum-internals-benchmark
  * https://www.red-gate.com/simple-talk/databases/postgresql/uncovering-the-mysteries-of-postgresql-auto-vacuum/
  * https://www.interdb.jp/pg/pgsql06/01.html
  * https://pganalyze.com/blog/visualizing-and-tuning-postgres-autovacuum
  * https://www.netdata.cloud/guides/postgres/postgres-autovacuum-not-running/
  * https://www.netdata.cloud/guides/postgres/postgres-dead-tuples-piling-up/
* reads causing writes
  * https://kushalacharya.info.np/writing/beyond-the-query-postgres
  * noop write https://www.percona.com/blog/a-tale-of-two-databases-no-op-updates-in-postgresql-and-mysql/
  * https://www.enterprisedb.com/blog/impact-full-page-writes
  * https://postgres.fm/episodes/reads-causing-writes
* fillfactor
  * https://www.cybertec-postgresql.com/en/what-is-fillfactor-and-how-does-it-affect-postgresql-performance/
* UUID handling
  * https://www.enterprisedb.com/blog/sequential-uuid-generators
  * https://dev.to/umangsinha12/postgresql-uuid-performance-benchmarking-random-v4-and-time-based-v7-uuids-n9b
* WAL and checkpoints
  * https://www.cybertec-postgresql.com/en/postgresql-what-is-a-checkpoint/
  * https://www.percona.com/blog/postgresql-checkpoints-buffers-and-wal-usage-with-percona-monitoring-and-management/
  * https://www.interdb.jp/pg/pgsql09/07.html
  * https://www.percona.com/blog/importance-of-tuning-checkpoint-in-postgresql/
  * https://postgrespro.com/blog/pgsql/5967965
  * https://www.enterprisedb.com/blog/basics-tuning-checkpoints
* visibility
  * https://www.highgo.ca/2024/04/19/a-deeper-look-inside-postgresql-visibility-check-mechanism/
* bloat
  * https://medium.com/@jramcloud1/understanding-and-managing-bloating-in-postgresql-a-complete-guide-for-dbas-95f50670b488
* write amplification
  * https://medium.com/@Nexumo_/7-postgres-write-amplification-fixes-before-after-0605fa4009b1 
  * https://www.percona.com/blog/benchmarking-postgresql-the-hidden-cost-of-over-indexing/
  * https://dev.to/godofgeeks/write-amplification-in-databases-3b1e


