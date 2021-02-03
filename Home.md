Welcome to the armor wiki!

# What is Armor

Armor is a entity based columnar storage format. It is column based similar to Parquet but is focused on building column based tables in a fashion that is easy to write to. We achieve this by taking a entity based approach. So rather than strictly insert/delete/update rows, we update entities. The entities can be a one to one or one to many. It is up to the user to decide. Natively the format tracks entities. This allows for quicker insert,updates and deletes. See further documentation for details.

# How is Armor broken down

There are three main parts this repo which are base core support classes, write classes, and reading classes. At its core Armor is just file format **_it does NOT define HOW you write to or build an armor file_**. It also _**does NOT define HOW you read the files**_. It use up to the implementation to decide what is the best way to read and write to files.

However, the library does provide a set of patterns and classes to read and write Armor files. On the read side we primarily deal with 2 ways to read armor files which is locally on disk via a set of APIs or a specialized reader that is optimized for PrestoDB that reads the file as quickly and efficiently as possible. 

Writing Armor files can be customized to suit whatever the use-case is, but out of the box we provide ways to write Armor files either to local disk or Amazon S3. There are probably a ton of other ways and destinations you can write armor files to, but as of today, we are primarily focused on writing to S3 in the most consistent, transactional, and efficient way possible.

# Armor Format Advantages/Disadvantages

The Armor format has its advantages and disadvantages when it comes to other formats, below is a general list between the pros/cons.

## Advantages
 * Very simple format with little influence from outside frameworks. It was designed to be used by micoservices.
 * The format lends itself to faster writes compared to its peers due to the built-in index each column stores.
 * Allows for soft deletes
 * Columns are individual pieces and are completely independent from other columns within the same table.
 * Format lends itself to fit various data patterns

## Format Disadvantages
 * The format doesn't lend itself to perfectly balanced columns.
 * One to many style tables doesn't easily allow for partial updates of an entity.
 * Since columns are individual files, then ensuring consistency among column peers is more complex.

