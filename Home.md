# Data base schema

Index schema version 1.0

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

