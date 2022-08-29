# The tianmu_column_id Table
This is a read-only table stores table schema infos that are loaded in `Tianmu`.
The table schema includes three fields:

| Field      |    Type | annotation |
| :-------- | --------:|-----:|
| ID      |    bigint(21) unsigned | A unique identifier |
| COLUMN_NAME     |  varchar(64) |Column name|
| TABLE_ID  | varchar(64) | The ID of the table to which the column belongs|

# The tianmu_table_id Table
Just like `tianmu_column_id`, `tianmu_table_id` is a read-only table that stores `ID`,`NAME`,`SCHEMA_NAME`,`TABLE_NAME` loaded in `Tianmu`.

| Field      |    Type | annotation |
| :-------- | --------:|-----:|
| ID      |    bigint(21) unsigned | A unique identifier for this table|
| FULL_NAME     |  varchar(64) | The full name with schema, e.g.: testdb.t1|
| SCHEMA_NAME  | varchar(64) | The schema that the table belongs to |
| TABLE_NAME  | varchar(64) | The table name |

# The tianmu_exec_stats Table
The tianmu_exec_stats table stores statistics during the query executed in `Tianmu backend nodes`. One row for each `backend node` with a maximum of 1000 queries.

| Field      |    Type | annotation |
| :-------- | --------:|-----:|
| QUERY_ID      |    bigint(21) unsigned | The query ID executed in Tianmu |
| NODE_ID     |  varchar(32) | The tianmu node ID executed the query above |
| EXEC_TEXT  | json | Stores execution statistics during query |

# The tianmu_query_stats table
Just like `tianmu_exec_stats` table, the exact query message is recorded in `tianmu_query_stats` with the last 1000 executed queries, both for   
successfully and failed queries. The text message stores in `json` format.

| Field      |    Type | annotation |
| :-------- | --------:|-----:|
| QUERY_ID      |    bigint(21) unsigned | The query ID executed in Tianmu |
| QUERY_TEXT     | json | stores the exact query |
| QEXEC_TEXT  | json | Stores execution logs during query |
| QKRN_TEXT  | json | Stores logical query execution plan |
| QEXEC_TEXT  | json | Stroes physical query execution plan. |

# The tianmu_nodes Table
This is a read-only table. It saves tianmu nodes information. The table schema has next columns.

| Field     |    Type | annotation |
| :-------- | --------:|-----:|
| ID        | bigint(21) unsigned | A unique identifier for the Tianmu node. | 
| CORES     | int | The number of cores used in Tianmu node. | 
| MEMORY_USAGE     | bigint(21) | Memory usage in Tianmu node, recorded in bytes, refresh every 4 seconds |
| MEMORY_TOTAL     | bigint | Total memory allocated from Tianmu node, recoreded in bytes | 
| STATUS     | enum | The status of the Tianmu node: (NOTAVAIL_STATE, AVAIL_STATE, DOWN_STATE, IDLE_STATE, DEAD_STATE) | 
| IP     | varchar(32) | The address of Tianmu node| 
| PORT     | int | The port of tianmu node | 
| CLUSTER_EVENT_NUM     | int | The number of cluster events such as node down, node up, and so on.| 
| NUM_OBJSTORE_GETS     | int | Number of GET requests from the node to the object store.| 
| NUM_OBJSTORE_PUTS     | int | The number of PUT requests from the node to the object store.| 
| NUM_OBJSTORE_DELETES     | int | The number of DELETE requests from the node to the object store.| 

