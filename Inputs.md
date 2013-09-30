Inputs are the data that the [[Pusher]] iterates on. It populates the current row
with the entry from a single input at a time, until all the inputs are
processed.

The most common Inputs are text files, gzipped or not, in TSV format:

* **InputFile**: single file, options to skip a header.
* **InputFileGroup**: wildcard matching of the filenames, read each file in a serial
manner.
* **InputBinayFile**: single file in binary format, with fixed-length records. Each
column can be any number of bytes. Values are presented as decimal or
hexadecimal.

Sisyphus can also iterate through the different types of [[hashtables|Keys]]:
**InputKey**, **InputKeyMap**, **InputKeyBinding**, **InputKeyDouble**

There is also a few special Inputs used for [[sorting|Sorting]] and [[joining|Joining]]:
**InputMergeSorted**, **InputJoinSorted** (parallel read, see [[Sorting]] and [[Joining]])


Any iterable Object can get an associated Input, by extending the base class
**Input** (abstract). Alternatively, custom inputs can be implemented easily by extending the class **InputCustom**. See **InputSplitRows** in examples for a class that splits merged rows.

[[Previous: Schemas|Schemas]] - [[Next: Outputs|Outputs]]
