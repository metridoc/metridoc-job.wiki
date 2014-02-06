This service leverages the [CamelGLite](https://github.com/upenn-libraries/camel-glite) project which in turn wraps the [Apache Camel](http://camel.apache.org/) project.  It assists with routing data from various endpoints which could be databases, file systems, message busses, etc.  An endpoint is defined by a url.  The available components for Apache Camel are documented [here](http://camel.apache.org/components.html)

We added one component of our own, `sqletl` (formerly sqlplus, renamed to avoid confusion with Oracle's sqlplus product).  It is used for streaming data from or to a database.  

```groovy
//mdoc https://raw.github.com/metridoc/metridoc-job/master/metridoc-job-cli/src/recipes/beyondScripts/camelExamples/sqletlExample.groovy
import metridoc.utils.DataSourceConfigUtil
import groovy.sql.Sql
import metridoc.core.services.CamelService

/*
  make sure you don't use def fooBarDataSource, otherwise the variable will not be bound and usable by sqletl
*/
fooBarDataSource = DataSourceConfigUtil.embeddedDataSource
def sql = new Sql(fooBarDataSource)

def camelService = includeService(CamelService)

sql.execute("create table foo (foobar int)")
sql.execute("create table bar (foobar int)")
sql.execute("insert into foo values (1)")
sql.execute("insert into foo values (2)")
sql.execute("insert into foo values (3)")

assert 0 == sql.firstRow("select count(*) as total from bar").total

camelService.consume("sqletl://FOO?dataSource=fooBarDataSource") {resultSet ->
	camelService.send("sqletl://BAR?dataSource=fooBarDataSource", resultSet)
}

assert 3 == sql.firstRow("select count(*) as total from bar").total

```

In this example we move data from one table to another.  For simple situations like this where tables have identical structures, `sqletl` only needs the name of the table.  Now consider

```groovy
//mdoc https://raw.github.com/metridoc/metridoc-job/master/metridoc-job-cli/src/recipes/beyondScripts/camelExamples/sqletlExample.groovy

sql.execute("create table baz (baz int)")

camelService.consume("sqletl://select foobar as baz from FOO?dataSource=fooBarDataSource") {resultSet ->
	camelService.send("sqletl://BAZ?dataSource=fooBarDataSource", resultSet)
}

assert 3 == sql.firstRow("select count(*) as total from baz").total

camelService.consume("sqletl://FOO?dataSource=fooBarDataSource") {resultSet ->
	camelService.send("sqletl://insert into BAZ values (:foobar)?dataSource=fooBarDataSource", resultSet)
}

assert 6 == sql.firstRow("select count(*) as total from baz").total
```

from this snippet you can see that `sqletl` can also accept parameterized queries.

####CamelService Methods

**consume(String endpoint, Closure closure)** - a blocking consume that will consume one message when it becomes available.
If no message is ever available from the `endpoint`, this method will block forever

**consumeForever(String endpoint, Closure closure)** - consumes messages from the `endpoint` forever.  Every 5 seconds the 
method checks if the thread has been interrupted and stops if it has.

**consumeForever(String endpoint, long wait, Closure closure)** - same as above, but you can set the period for the 
interruption check

**consumeNoWait(String endpoint, Closure closure)** - consumes a message only if it is immediately available

**consumeWait(String endpoint, long wait, Closure closure)** - consumes a message only if it is available within the specified time limit.

**consumeTillDone(String endpoint, long wait = 5000L, Closure closure)** - keeps on consuming messages until no messages are available within the given time limit.  Especially useful for message buses.

**addRoutes(RouteBuilder routeBuilder)** - add routes to the underlying camel context

**addRoutes(Closure closure)** - add routes to the underlying camel context using a closure.  A `gdsl` exists to assist in
code completion in Intellij

**send(String endpoint)** - sends an empty exchange to an endpoint

**send(String endpoint, body)** - sends an exchange with the body

**send(String endpoint, body, Map headers)** - sends an exchange with the body and map

**asyncSend(String endpoint, body)** - asynchronously sends an exchange with the body to an endpoint

**asyncSend(String endpoint, body, Map headers)** - asynchronously sends an exchange with the body and headers to an 
endpoint  


####CamelService bindings

As seen in the `sqletl` example (ie fooBarDataSource), certain camel urls can contain references to objects.  As long as an object is bound to the script, then it is accessible via the url.  Remember, when binding a variable in a script, you should declare it without `def`.  For more details regarding script binding, please see the groovy [documentation](http://groovy.codehaus.org/Scoping+and+the+Semantics+of+%22def%22).

####Data Conversions

When consuming a message, `CamelService` will attempt to convert the incoming data to whatever is specified by the closure. The raw message is a camel Exchange. Assuming that the body of the exchange is a String, the following examples would be valid:

```groovy
//mdoc https://raw.github.com/metridoc/metridoc-job/master/metridoc-job-cli/src/recipes/beyondScripts/camelExamples/camelDataConversions.groovy

import metridoc.core.services.CamelService
import org.apache.camel.Exchange

def service = includeService(CamelService)

service.send("seda:foo", "bar1")
service.send("seda:foo", "bar2")
//grabbing exchange
service.consume("seda:foo") {Exchange exchange ->
    println exchange.in.body
}
//grabbing exchange
service.consume("seda:foo") {String message ->
    println message
}
```

Behind the scenes, `CamelService` tries to convert the message using camel's conversion tools, if it fails a GroovyCastException is thrown.
