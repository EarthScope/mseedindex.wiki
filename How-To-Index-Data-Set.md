# Building a time series index for miniSEED

## Using [SQLite](https://www.sqlite.org/)

In the most straightforward scenario indexing miniSEED in one or more files is as simple as:

`$ mseedindex -sqlite timeseries.sqlite <miniSEED files>`

This would create an SQLite database file named `timeseries.sqlite`, a table with the default name of `tsindex` (and associated indexes) and scan all specified files.

### Steps for bulk indexing new data

1. *(Optional)* Turn on WAL mode for for more efficiency if loading a huge volume of data, especially if scanning files in parallel. Using the SQLite command line tool open the database with `sqlite timeseries.sqlite` and issue this statement: 

    `sqlite timeseries.sqlite 'PRAGMA journal_mode=wal;'`
1. Index each target file with `-noup`<sup>1</sup> option: 

    ```for each file:
       mseedindex -sqlite timeseries.sqlite -noup miniSEEDfile
    ```
1. *(Optional)* Create the all_channel_summary table, useful for optimizing queries to large index tables.  Using the SQLite command line tool open the database with `sqlite timeseries.sqlite` and issue these statements: 

   ```DROP TABLE IF EXISTS all_channel_summary;
   CREATE TABLE all_channel_summary AS
      SELECT network,station,location,channel,
      min(starttime) AS earliest, max(endtime) AS latest, datetime('now') as updt
      FROM tsindex
      GROUP BY 1,2,3,4;
    ```
1. *(Optional)* Run ANALYZE on index table to increase usage.  Using the SQLite command line tool open the database with `sqlite timeseries.sqlite` and issue this statement: 

    `sqlite timeseries.sqlite 'ANALYZE tsindex;'`
1. *(Optional)* If you turned on WAL mode, you may wish to turn it back off for compatibility with older versions of SQLite.  It should not effect SELECT query efficiency.  Using the SQLite command line tool open the database with `sqlite timeseries.sqlite` and issue this statement: 

    `sqlite timeseries.sqlite 'PRAGMA journal_mode=delete;'`