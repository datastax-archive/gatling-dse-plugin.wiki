In some cases you may want to change the consistency level dynamically based on a value in the session. This may be accomplished with the [`doIf()`](https://gatling.io/docs/2.3/general/scenario/#doif), [`randomSwitch()`](https://gatling.io/docs/2.3/general/scenario/#randomswitch), or [`doSwitch()`](https://gatling.io/docs/2.3/general/scenario/#doswitch) method on a chain. See the following simulation as an example:

```scala
class BranchingStatementSimulation extends BaseCqlSimulation {

  val table_name = "test_table_simple"

  createTestKeyspace
  createTable

  val dseProtocol = dseProtocolBuilder.session(session) //Initialize Gatling DSL with your session

  val insertId = 1
  val insertStr = "one"

  val simpleStatementInsert = s"""INSERT INTO $testKeyspace.$table_name (id, str) VALUES ($insertId, '$insertStr')"""

  val insertCql = cql("Insert_Statement")
    .executeStatement(simpleStatementInsert).check(exhausted is true).check(rowCount is 0)
  val quorumGroup = group("LOCAL_QUORUM"){exec(insertCql.withConsistencyLevel(ConsistencyLevel.LOCAL_QUORUM))}
  val oneGroup = group("LOCAL_ONE"){exec(insertCql.withConsistencyLevel(ConsistencyLevel.LOCAL_ONE))}

  val scn = scenario("Branching Statement")
    .randomSwitch(
       50 -> quorumGroup
       50 -> oneGroup
    )
    .pause(1.seconds)

  setUp(
    scn.inject(constantUsersPerSec(1500) during 1.seconds).protocols(dseProtocol)
  ).assertions(
    global.failedRequests.count.is(0)
  )

  def createTable: ResultSet = {
    val table =
      s"""
      CREATE TABLE IF NOT EXISTS $testKeyspace.$table_name (
      id int,
      str text,
      PRIMARY KEY (id)
    );"""

    session.execute(table)
  }
}
```