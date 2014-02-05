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

from this snippet you can see that `sqletl` can also accept parameterized queries  