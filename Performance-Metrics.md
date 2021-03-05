Concurrent 1 billion table presto read tests

```
select avg(compliance)
FROM (
    select assetid, (passing/total) as compliance FROM (
        select assetid, SUM(CASE result WHEN 'P' THEN 1.0 WHEN 'F' THEN 0.0 ELSE 0.0 END) AS passing, count(assetid) as total
        from armor."org111222".target_tablename GROUP BY assetid )
)
```

| Concurrent Queries | query time (seconds) |
| ------------------ | -------------------- |
|1|7|
|5|30|
|10|55|
|20|105|



```
select avg(compliance) FROM (
    select policyId, ruleId, (passing/total) as compliance FROM ( 
        select policyId, ruleId, SUM(CASE result WHEN 'P' THEN 1.0 WHEN 'F' THEN 0.0 ELSE 0.0 END) AS passing, count(*) as total
        from armor."org111222".target_tablename
        GROUP BY policyId, ruleId
    )
)

```

| Concurrent Queries | query time (seconds) |
| ------------------ | -------------------- |
|1|9|
|5|40|
|10|77|
|20|156|


8 core, 16 hyperthreads, JVM 8GB RAM


| Approach    | Writing 1 million records | Read 1 million records |
| ----------- | ----------- | -----------|
| Parquet with SNAPPY compression | 0.8 secs (1MB) | 0.7 secs |
| Parquet with GZIP compression	  | 0.8 secs (54 KB) | 0.5 secs |
| ARMOR with ZSTD compression	  | 1.4 secs (40KB) | 0.7 secs |

* 2 or more tests were run
* Local box testing
* **Reading with armor was with the SlowReader API**

10 million record writes
| Run 1 | Run 2 | Run 3 | Run 4 |
| --- | --- | --- | --- |
| 5.7s | 6.9s | 6.0s | 6.2s |


| 50 Million records | 100 million records |
| ----------- | ----------- |
|  78 seconds |   4min+ | 






