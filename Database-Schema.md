The database schema is designed to serve as an index and summary of time series data to address multiple use cases.

One of the main uses is to efficiently search for and access data by minimizing the need to read data unnecessarily.  To this end, a row in the indexing schema represents a contiguous section, aka byte range, of a file containing data from the same time series.  For miniSEED this means a section of a file containing data records from the same network, station, location, channel and quality.   The data section may contain out of order records (although it is better if they are in time order) or time tears (gaps or overlaps) but it will be the same time series.

Other important use cases are to build various summaries of data holdings to report data availability, synchronize holdings, etc.

# Index schema version 1.0

| Field     | Type           | Description |
|-----------|----------------|-------------|
|id         |serial/int      | A row identifier, auto-incrementing|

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