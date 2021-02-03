# Writing Armor files to scale in a multi-tenant fashion.

The Armor file format defines how data should be saved in a columnar style format. It doesn't outline how writing and building an Armor file should be done. When this project was started we wanted had three goals in mind 1) Make building armor files as simple as possible. 2) Build it in such a way that it can scale 3) It must be multi-tenant

# Terms

* Shard
* Table
* Tenant
* ColumnFile



