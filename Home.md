The mseedindex programs reads Mini-SEED, determines contiguous data sections of time series (same network, station, location, channel and quality) and synchronizes information about each data section with a [database](Database_schema).

The location of a given section is represented in the database as starting at a byte offset in a file and a count of bytes that follow. Each section of data is a row in the schema.

Data files should be scanned or synchornized when they are in-place. By default the absolute path to each input file will be resolved and stored.

Any existing rows in the database that match the file being synchronized will be replaced during synchronization.  This operation is done as a database transaction containing all deletions and all insertions.  See *FILE VERSIONING* for a description of how to avoid race conditions while simultaneously updating data files and extracting data.

PostgreSQL (version >= 9.1) and SQLite3 are supported as target databases.  When using Postgres the specified table is expected to exist.  When using SQLite both the database file and table will be created as needed, along with some indexes on common fields.

When an input file is full SEED including both SEED headers and data records all of the headers will be skipped.
