# The tianmu_column_id Table
This is a read-only table stores table schema infos that are loaded in `Tianmu`.
The table schema includes three fields:

| Field      |    Type | annotation |
| :-------- | --------:|-----:|
| ID      |    bigint(21) unsigned | A unique identifier |
| COLUMN_NAME     |  varchar(64) |Column name|
| TABLE_ID  | varchar(64) | The ID of the table to which the column belongs|

# The tianmu_exec_stats Table
The tianmu_exec_stats table stores statistics during the query executed in `tianmu backend nodes`. One row for each `backend node` with a maximum of 1000 queries.

| Field      |    Type | annotation |
| :-------- | --------:|-----:|
| QUERY_ID      |    bigint(21) unsigned | The query ID executed in tianmu |
| NODE_ID     |  varchar(32) | The tianmu node ID executed the query above |
| EXEC_TEXT  | json | Stores execution statistics during query |



