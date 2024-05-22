# Design goals

## Packages and package files

* Treat as a hierarchy, where each item has one parent and zero or more children objects
* If item is a file, read the top-level of children, but perhaps hold off reading sub-children, unless user-specified? Some files may not exist.
* Each part is part of the hierarchy too, consisting of scalars, lists, dicts and/or tabular components
* Track objects like ruamel.yaml?
* `__init__` method recrates everything
* `load()`/`write()` methods instantiates a file reader / writer object

## File Reader/Writer

* Handles PathLike or str to files to open for reading or writing (e.g. [this](https://stackoverflow.com/a/26590797/))
* But also file-like objects for reading or writing
* Allow context manager? Auto close or not?
* For reading, allow tri-status of not read / partially read / fully read (perhaps `read=` `False`/`None`/`True`?)
* For writing, similar tri-status of not written / partially written / fully written (perhaps `written=` `False`/`None`/`True`?)

## Large files

* E.g. Heads/CellByCell/Concentration
* Allow formatted or unformatted (including combinations of Fortran unformatted or binary/stream, byte order, float size, int size)
* Read full index of records, provide as numpy array and/or pandas frame method
* Don't read full file into memory, but have as a file-like pointer with special methods
* Eventually write methods?
