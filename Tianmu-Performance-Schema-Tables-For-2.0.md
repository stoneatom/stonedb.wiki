# The tianmu_column_id Table
This is a read-only table stores table schema infos that are loaded in `Tianmu`.
The table schema includes three fields:

| Field      |    Type | annotation |
| :-------- | --------:|-----:|
| ID      |    bigint(21) unsigned | A unique identifier |
| COLUMN_NAME     |  varchar(64) |Column name|
| TABLE_ID  | varchar(64) | The ID of the table to which the column belongs|

# The tianmu_table_id Table
Just like `tianmu_column_id`, `tianmu_table_id` is a read-only table that stores `ID`,`NAME`,`SCHEMA_NAME`,`TABLE_NAME` loaded in `tianmu`.

| Field      |    Type | annotation |
| :-------- | --------:|-----:|
| ID      |    bigint(21) unsigned | A unique identifier for this table|
| FULL_NAME     |  varchar(64) | The full name with schema, e.g.: testdb.t1|
| SCHEMA_NAME  | varchar(64) | The schema that the table belongs to |
| TABLE_NAME  | varchar(64) | The table name |

# The tianmu_exec_stats Table
The tianmu_exec_stats table stores statistics during the query executed in `tianmu backend nodes`. One row for each `backend node` with a maximum of 1000 queries.

| Field      |    Type | annotation |
| :-------- | --------:|-----:|
| QUERY_ID      |    bigint(21) unsigned | The query ID executed in tianmu |
| NODE_ID     |  varchar(32) | The tianmu node ID executed the query above |
| EXEC_TEXT  | json | Stores execution statistics during query |

# The tianmu_query_stats table
Just like `tianmu_exec_stats` table, the exact query message is recorded in `tianmu_query_stats` with the last 1000 executed queries, both for   
successfully and failed queries. The text message stores in `json` format.

| Field      |    Type | annotation |
| :-------- | --------:|-----:|
| QUERY_ID      |    bigint(21) unsigned | The query ID executed in tianmu |
| QUERY_TEXT     | json | stores the exact query |
| QEXEC_TEXT  | json | Stores execution logs during query |
| QKRN_TEXT  | json | Stores logical query execution plan |
| QEXEC_TEXT  | json | Stroes physical query execution plan. |


