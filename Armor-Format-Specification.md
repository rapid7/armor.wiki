# Terminology

Before diving into the specification, I'd first like to highlight specific referenced terms in the specification. Please refer to this list and its definition as we go into the specification.

* ColumnFile - A single file that represents column in a table. The file itself is composed of of at least 3 but at most 5 parts which are metdata, entity dictionary, value dictionary, entity index, and row goup.
* Metadata - Store metadata about the column including statistics, when it was compressed if its compressed etc.
* Entity - An atomic unit to write, update, delete data in armor.
* Dictionary - Encodes string values and assign surrogate integers within each file.
* EntityIndex - An index that tracks the the state of entity within the rowgroup. Also contains extra information about its version, instanceId, and whether it still exists.
* RowGroup - The section of armor that stores values for the columns. Think of it as all your row data resides here.
* Roaring Bitmap - A technology used help keep track of null values using a type of compressed bitmap.

# ColumnFile

A file file is composed of 3 to 5 parts.





![ColumnFile format](https://github.com/rapid7/armor/blob/master/ColumnFile.png)

# EntityRecord Index

![Entity Record Index](https://github.com/rapid7/armor/blob/master/EntityRecordIndex.png)