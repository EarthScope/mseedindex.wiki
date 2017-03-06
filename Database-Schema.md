The database schema is designed to serve as an index and summary of time series data to address multiple use cases.

One of the main uses is to efficiently search for and access data by minimizing the need to read data unnecessarily.  To this end, a row in the indexing schema represents a contiguous section, aka byte range, of a file containing data from the same time series.  For miniSEED this means a section of a file containing data records from the same network, station, location, channel and quality.   The data section may contain out of order records (although it is better if they are in time order) or time tears (gaps or overlaps) but it will be the same time series.

Other important use cases are to build various summaries of data holdings to report data availability, synchronize holdings, etc.

# Index schema version 1.0

| Field       | Postgres Type  | Description |
|:---------------|:------------------|-------------|
|`id`         |serial/int      |A row identifier, auto-incrementing|
|`network`    |varchar(2)      |Network identifier, e.g. SEED network code|
|`station`    |varchar(5)      |Station identifier, e.g. SEED station code|
|`location`   |varchar(2)      |Location identifier, e.g. SEED location ID|
|`channel`    |varchar(3)      |Channel identifier, e.g. SEED channel codes|
|`quality`    |varchar(1)      |Quality identifier, e.g. SEED quality indicator|
|`starttime`  |timestamp&nbsp;w/TZ  |Earliest time for data section with microsecond resolution|
|`endtime`    |timestamp&nbsp;w/TZ  |Latest time for data section with microsecond resolution|
|`samplerate` |numeric(10,6)   |Reference sample rate in samples/second|
|`filename`   |varchar(256)    |Name of file containing data|
|`byteoffset` |numeric(15,0)   |Byte offset in file to beginning of data section|
|`bytes`      |numeric(15,0)   |Total number of bytes in the data section|
|`hash`       |varchar(64)     |MD5 hash of data section|
|`timeindex`  |hstore          |A set of key-value pairs, where keys are epoch times and values are byte offsets|
|`timespans`  |numrange[]      |Array of epoch time value ranges, the start and stop of each segment of data in section|
|`timerates`  |numeric(10,6)[] |Array of sample rates corresponding to the `timespans`.  If **NULL** the reference _samplerate_ value is appropriate for all spans.|
|`format` ^2  |varchar(8)      |Identifier for data format.  If **NULL** the format is miniSEED.|
|`filemodtime`|timestamp&nbsp;w/TZ  |Modification time of the file|
|`updated`    |timestamp&nbsp;w/TZ  |Time of last update of the data section, changed when MD5 changes.  If no existing time present, will be the same as the modification time.|
|`scanned`    |timestamp&nbsp;w/TZ  |Time of last scan and update to this entry.|

## PostgreSQL CREATE statement

A create statement and suggested indexes for [PostgreSQL](https://www.postgresql.org/) are below.  For increased access efficiency with very large data sets, this table may also be partitioned on start time, or some other field that makes sense for the set.

```SQL
CREATE TABLE tsindex
(
  id serial,
  network character varying(2) NOT NULL,
  station character varying(5) NOT NULL,
  location character varying(2) NOT NULL,
  channel character varying(3) NOT NULL,
  quality character varying(1) NOT NULL,
  starttime timestamp with time zone NOT NULL,
  endtime timestamp with time zone NOT NULL,
  samplerate numeric(10,6) NOT NULL,
  filename character varying(256) NOT NULL,
  byteoffset numeric(15,0) NOT NULL,
  bytes numeric(15,0) NOT NULL,
  hash character varying(64),
  timeindex hstore,
  timespans numrange[],
  timerates numeric(10,6)[],
  format character varying(8),
  filemodtime timestamp with time zone NOT NULL,
  updated timestamp with time zone NOT NULL,
  scanned timestamp with time zone NOT NULL
);
```

## Suggested PostgreSQL indexes

```SQL
CREATE INDEX tsindex_filename_idx
  ON tsindex
  USING btree
  (filename);

CREATE INDEX tsindex_nslcq_idx
  ON tsindex
  USING btree
  (network, station, location, channel, quality);

CREATE INDEX tsindex_starttime_idx
  ON tsindex
  USING btree
  (starttime);

CREATE INDEX tsindex_endtime_idx
  ON tsindex
  USING btree
  (endtime);

CREATE INDEX tsindex_updated_idx
  ON tsindex
  USING btree
  (updated);
```