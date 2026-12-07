# Technical Skills: Databases & Persistence

## PostgreSQL & Relational Systems
- **ACID Transactions & Isolation Levels**: Deep experience with `Read Committed`, `Repeatable Read`, and `Serializable` isolation levels. Handling serialization anomalies and phantom reads.
- **Locking Mechanisms**: Pessimistic row-level locking (`SELECT ... FOR UPDATE`, `SKIP LOCKED`, `NOWAIT`), optimistic concurrency control via integer version counters, and deadlock prevention through deterministic lock sorting.
- **Indexing & Performance**: B-Tree, GIN, GiST, BRIN, and composite indexes. Query analysis with `EXPLAIN (ANALYZE, BUFFERS)`, connection pool sizing (`MaxOpenConns`, `MaxIdleConns`, connection lifetime).
- **pgvector**: High-dimensional vector storage (`Vector(384)`), HNSW (`m=16, ef_construction=64, ef_search=64`, `SET LOCAL hnsw.iterative_scan = strict_order`) and IVFFlat vector index configurations, cosine distance (`<=>`), 10k/100k ANN benchmarking (`5.50 ms p95` / `243.2 QPS` @ 10k; `11.9x` p50 speedup @ 100k), declarative tenant partitioning design, and RAG/precedent retrieval pipelines.
- **Managed Cloud PostgreSQL Topology (Neon + AWS RDS)**: Split ARDA workloads between managed **Neon PostgreSQL** (`-pooler` PgBouncer endpoints with cold-start retry backoff for runtime pods + direct endpoints for Helm hook migration Jobs) and VPC-private **AWS RDS PostgreSQL 16.11** (`rds.force_ssl=1`, verified via `global-bundle.pem` CA ConfigMap) for Temporal persistence.
- **ORM & Drivers**: GORM, SQLAlchemy + `asyncpg`, raw SQL with `database/sql`, `pgx/v5` driver, and versioned schema migrations with `Alembic` and `golang-migrate`.

## In-Memory & NoSQL Stores
- **Redis & Dragonfly**: Caching strategies (Cache-Aside, Write-Through), distributed locks (Redlock algorithm, TTL leases), sliding-window rate limiting, Pub/Sub, Redis Hashes, Sets, Sorted Sets, and Bloom filters for fast membership testing.
- **MongoDB**: Document data modeling, aggregation pipelines, replica sets, and indexing.

