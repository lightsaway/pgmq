# PGMQ delayed reads

These are local PostgreSQL 17.12 results on arm64 with 4 MB work_mem and 128 MB shared_buffers. Each file contains the median and p95 in milliseconds, followed by a separate read with auto_explain enabled to capture the nested claim plan and buffers. The first two calls warm up the function. Each of the next 20 reads claims the same batch in a subtransaction that rolls back.

[Benchmark SQL](https://github.com/lightsaway/pgmq/blob/93deb9c/pgmq-extension/test/manual/sql/read_stale_stats.sql) and [PR discussion](https://github.com/pgmq/pgmq/pull/609)

- original is 1.13.2 from 51468f6.
- cutoff uses the read function from 11b6b9e.
- upgraded is 1.13.2 upgraded to the proposed 1.13.3 from 93deb9c.

Numbers in filenames are the percentage visible out of a million messages. The lowest IDs become visible first unless the file says last or mixed. Each run starts with all messages delayed by one day, autovacuum disabled and VACUUM ANALYZE. Only VACUUM runs after changing visibility.

| Visible | Original median (ms) | Cutoff median (ms) | Guard median (ms) |
| --- | ---: | ---: | ---: |
| 0% | 84.742 | 0.065 | 0.084 |
| First 10% | 0.089 | 12.452 | 0.106 |
| First 50% | 0.088 | 53.904 | 0.109 |
| 100% | 0.088 | 105.184 | 0.100 |
| Last 10% | 75.637 | 12.436 | 76.159 |
| Mixed 10% | 0.099 | 12.803 | 0.126 |

[CloudWatch chart](rds-cpu.png) shows the original cutoff backport on a different system. The new guard has only been tested locally.
