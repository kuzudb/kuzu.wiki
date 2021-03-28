Core Features
- Unstructured Properties (Storage, QP)
- Nulls (QP)
- Updates (Storage, Frontend)
- Variable-length joins with minimum and maximum (min...max). No need to store pure * or we can just default to 1...maxHop, which we can set to 15 or something (QP)
- Frontier-based joins for long paths (QP)
- Unlabeled Node and Rel Queries (QP)
- Optimizer (Frontend)
- Undirected Edges (Storage, QP)
- Sort Orders (Storage + QP) (Without this we cannot do well on any cyclic query)
- Aggregations (With special operators for aggregating over nodes) (QP, Frontend)
- Cypher Clauses: WITH, AS, ORDER BY (ASC/DESC), DISTINCT, LIMIT, CREATE, DELETE, REMOVE? (QP, Frontend)
- Profiler/Explain (Frontend)
- CLI to issue queries
- Main Client Drivers? We could ask JPMorgan but I think it makes sense to have Java and Python to start with
- User Documentation: How to set up and use the system, examples of queries, supported Cypher clauses.
- Performance optimizations: This includes a broad range of optimizations we might want to do from expression rewriting, to buffer manager optimizations, to data ingest optimizations, 
- Testing of the system: This involves setting up many end-to-end tests and can also be part of setting up a benchmarking infrastructure with a cron job that keeps track of the system's daily performance. I like what was desribed here.)
- Benchmarks against Neo4j, Tigergraph, Umbra using LDBC and possibly other workloads

Optional:
- Parameters and Stored Plans (We can limit this, so that this can be done for starting a query from different nodes) (Frontend)
- Optional MATCH (Frontend, QP)
- Shortest Paths (Frontend, QP)
- Regular Expressions in string predicates (Frontend, QP)
- exists(property) (Frontend, QP)
- Using paths/types in predicates (Frontend, QP)
- Basic web interface with a graph visualization
- Access Control, User Accounts/Passwords etc.?
