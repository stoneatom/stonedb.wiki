# The tianmu_column_id Table
This is a read-only table stores table schema infos that are loaded in `Tianmu`.
The table schema includes three fields:

| Field      |    Type | annotation |
| :-------- | --------:|-----:|
| ID      |    bigint(21) unsigned | A unique identifier |
| COLUMN_NAME     |  varchar(64) |Column name|
| TABLE_ID  | varchar(64) | The ID of the table to which the column belongs|



