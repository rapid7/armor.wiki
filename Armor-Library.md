This library out of the box provides ways to read/write single Armor column files. But it also provide ways to write and read files in a manner that suites most deployments. When we decided to expand this library to support more sophisticated deployments, our focus been on these 3 points below.

1. Simple easy to use API Armor files.
2. Dynamic schema discovery
3. Multi-tenant

In order to achieve these 3 points, this library has established a conventional pattern for storing the data. Using convention rather than explicit storing locations allows to use to avoid a centralized metastore approach. Rather the goal is to assume the files are setup in a certain way such that we know which tenant, what tables, and what columns exist.

# Armor library convention


## Column Id convention

## Transaction convention

## Armor Storage convention

/${tenant}/${table}/${shard}/${transaction}/columnFile





