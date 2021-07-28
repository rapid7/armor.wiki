# Write Performance Tests

Our write benchmarks are focused on burst writing at various different locking. Here are our input parameters and testing procedure.

* 840K json messages on s3
* Each msg is converted into an Armor entity object of 1 or more rows of 3 columns.
* Writes are done in at most 1K batches.
* There are 5 r5.4xlarge ec2 instances with 16 threads allocated for ingestion each.
* The targeted table is 51 million row table of 3 string columns all of similar length (approximately 20 bytes).
* Queues are defined in dynamodb.

## Test 1 (Lock on a table)

Our first test was locking and running on a single table. Our locking was done externally using redis to establish the lock. Once locked for each run we download 1K messages and trigger the write. This effectively allowed only 1 instance to process the table. However, since it has the lock, all 16 threads on the instance were used to write to the table. 

**3 hrs 50 minutes**

## Test 2 (Lock on a shard)

We altered the test run to begin group and locking at the shard level. Thus for a 16 shard tables where each shard goes from A-Z. Our group/lock strategy was based on a key combination of table and shard, Ex: table_A, table_B etc. Unlike Test 1 where the we could at most download 1K, our download rate increased since to a max potential of 16K messages. With this new approach our ability to create the table became.

**30 minutes**
 
