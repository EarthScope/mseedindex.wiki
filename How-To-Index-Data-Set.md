## Guidelines for indexing

* Files should be indexed in-place so the correct path is recorded.
* The full, absolute path to files is stored by default regardless of how the file is specified.  This behavior can be optionally modified using the `-kp` (keep path) option.
* Files should be indexed whenever they are created or replaced in a data set.
* Index entries must be deleted [via SQL](#removing-data-from-the-index) if an archive file is removed.
* The exit value of mseedindex should be checked to be sure the indexing was successful.

The _mseedindex_ program exits with a value of 0 if everything was successful and non-zero otherwise.

## Building a time series index using [SQLite](https://www.sqlite.org/)

In the most straightforward scenario indexing miniSEED in one or more files is as simple as:

`$ mseedindex -sqlite timeseries.sqlite <miniSEED files>`

This would create an SQLite database file named `timeseries.sqlite` if needed, a table with the default name of `tsindex` (and associated indexes) if needed and scan all specified files.

If files are changed, just run the command again on the file and all references in the index table will be updated.  See [FILE VERSIONING section in the manual](https://github.com/iris-edu/mseedindex/blob/master/doc/mseedindex.md#file-versioning) for a description of how to avoid race conditions while simultaneously updating data files and extracting data.

### Steps for bulk indexing new data

1. *(Optional)* Turn on WAL mode for for more efficiency if loading a huge volume of data, especially if scanning files in parallel. Using the SQLite command line tool issue this statement: 

    `sqlite timeseries.sqlite 'PRAGMA journal_mode=wal;'`
1. Index each target file with `-noup`[<sup>1</sup>](#1-about--noup) option: 

    ```
    for each file:
       mseedindex -sqlite timeseries.sqlite -noup miniSEEDfile
    ```
1. *(Optional)* Create the all_channel_summary[<sup>2</sup>](#2-about-all_channel_summary) table, useful for optimizing queries to large index tables.  Using the SQLite command line tool issue these statements: 

   ```
   DROP TABLE IF EXISTS all_channel_summary;
   CREATE TABLE all_channel_summary AS
      SELECT network,station,location,channel,
      min(starttime) AS earliest, max(endtime) AS latest, datetime('now') as updt
      FROM tsindex
      GROUP BY 1,2,3,4;
    ```
1. *(Optional)* Run ANALYZE on index table to optimize table index usage.  This can take some time.  Using the SQLite command line tool issue this statement:  

    `sqlite timeseries.sqlite 'ANALYZE tsindex;'`
1. *(Optional)* If you turned on WAL mode, you may wish to turn it back off for compatibility with older versions of SQLite.  It should not effect SELECT query efficiency.  Using the SQLite command line tool issue this statement:  

    `sqlite timeseries.sqlite 'PRAGMA journal_mode=delete;'`

#### **1. About `-noup`**

The `-noup` option instructs the program to *not* perform updates.  If the files to be scanned are known to be new to the index this is more efficient as it avoids the need to search for and replace existing entries for a given file.

#### **2. About all_channel_summary**

The `all_channel_summary` table is a useful addition to very large index tables to optimize access.  This table is a summary with a row for each distinct network, station, location and channel with earliest and latest data times for each.  Such a table is usually much smaller than the main index table and can be used to expand wildcards and reduce any given query to the main index table to entries known to be present.  The [`fetchIndexInfo.py`](https://raw.githubusercontent.com/iris-edu/mseedindex/master/extra/fetchIndexInfo.py) script included in the repository illustrates how such a table can be used.

## Building a time series index using [PostgreSQL](https://www.postgresql.org/)

If using PostgreSQL, the time series index table must already exist.  The table and useful indexes can be created using the statements described in the [Database Schema documentation](Database-Schema#postgresql-create-statement).

Once the table exists, indexing data is the same as described for SQlite except that the `-pghost` option must be specified to identify the database host.  Other options to specific port, database name, user and password are `-dbport`, `-dbname`, `-dbuser` and `-dbpass` respectively.

## Removing data from the index

If a file in a data set is removed it should be removed from the index as well.  This must be done via SQL with a statement similar to:

```SQL
DELETE FROM timeseries.tsindex WHERE filename='<Filename>'
```

Ideally a file would be removed from the index prior to being removed from the file system to avoid inconsistencies between the index and existing files.
