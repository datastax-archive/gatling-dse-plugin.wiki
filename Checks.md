gatling-dse-plugin implements a number of additional checks that could be applied to executed query via `check`, `withCheck`, or `withChecks` functions.  These checks are organized into several groups - common DSE checks, CQL-related checks, Graph-related checks.

# Global checks

| Name        | Description
| ----------- |-------------
| `exhausted` | true if this result set doesn't have more results
| `applied` | if query contained a conditional update, return whether it was successfully applied
| `rowCount` | Number of returned rows (note, that it will fetch all data!)

# Execution info and subsets

These checks are used to get access to information in [`ExecutionInfo` object](https://docs.datastax.com/en/drivers/java/3.5/com/datastax/driver/core/ExecutionInfo.html)

| Name        | Description
| ----------- |-------------
| `executionInfo` | `ExecutionInfo` object itself
| `achievedCL` | achieved consistency level
| `pagingState` | paging state of the query
| `queriedHost` | Cassandra host that coordinated this query
| `schemaAgreement` | true if the schema is in agreement after query execution
| `successfulExecutionIndex` | index of the execution that completed this query
| `triedHosts` | list of tried hosts for this query
| `warnings` | server-side warnings for this query

# CQL-related checks

| Name        | Description
| ----------- |-------------
| `resultSet` | complete [`ResultSet`](https://docs.datastax.com/en/drivers/java/3.5/com/datastax/driver/core/ResultSet.html) object. Please note that other checks, like, `rowCount`, `allRows`, etc., may exhaust the `ResultSet` and it won't contain data
| `allRows` | sequence of fetched [`Row`](https://docs.datastax.com/en/drivers/java/3.5/com/datastax/driver/core/Row.html) objects
| `oneRow` | first fetched [`Row`](https://docs.datastax.com/en/drivers/java/3.5/com/datastax/driver/core/Row.html)
| `columnValue` | get a column by name from data returned by query

# Graph-related checks

| Name        | Description
| ----------- |-------------
| `graphResultSet` | 
| `allNodes` | 
| `oneNode` | 
| `edges` | 
| `vertexes` | 
| `paths` | 
| `properties` | 
| `vertexProperties` | 

