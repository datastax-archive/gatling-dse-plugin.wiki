gatling-dse-plugin implements a number of additional checks that could be applied to executed query via `check`, `withCheck`, or `withChecks` functions.  These checks are organized into several groups - common DSE checks, CQL-related checks, Graph-related checks.

# Global checks

| Name        | Description
| ----------- |-------------
| `exhausted` | 
| `applied` | 
| `rowCount` | 


# Execution info and subsets

| Name        | Description
| ----------- |-------------
| `executionInfo` | 
| `achievedCL` | 
| `pagingState` | 
| `queriedHost` | 
| `schemaAgreement` | 
| `successfulExecutionIndex` | 
| `triedHosts` | 
| `warnings` | 



# CQL-related checks

| Name        | Description
| ----------- |-------------
| `resultSet` | 
| `allRows` | 
| `oneRow` | 
| `columnValue` | 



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

