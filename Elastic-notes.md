
# Durability notes
- `index.translog.durability=request` (default)
  - acks when all replicas fsync'ed
- `index.translog.durability=async`
  - fsync's each `index.translog.sync_interval`

# Strongest consistency guarantees
From ES public slack:

> Aleksandr Shamukov <br>
> Actually, I’m looking for a way to make strongest consistency guarantees, e.g.:
> - treat indexing request succeed only if all replicas succeed (it is ok to pause indexing on every node problem)
> - be sure that any locally-node-served read request gets latest state (even if this node is isolated) (given immediate refresh_policy when indexing)
>
> David Turner (ES dev) <br>
> Elasticsearch does not offer these guarantees today



# Articles quick lookup

| Keywords | Link |
|--|--|
| - directories layout <br> - some refresh/flush details | https://www.elastic.co/blog/found-dive-into-elasticsearch-storage | 
| - flush details | https://www.elastic.co/guide/en/elasticsearch/reference/current/indices-flush.html |
| - translog <br> - writing guarantees <br> - durability <br> - fsync | https://www.elastic.co/guide/en/elasticsearch/reference/current/index-modules-translog.html |
| - deletions replaying <br> - shard history retention leases| https://www.elastic.co/guide/en/elasticsearch/reference/current/index-modules-history-retention.html | 
| - basic write/read model <br> - writing stages <br> - failure handling | https://www.elastic.co/guide/en/elasticsearch/reference/current/docs-replication.html#demoted-primary |
| | https://www.elastic.co/guide/en/elasticsearch/resiliency/current/index.html |