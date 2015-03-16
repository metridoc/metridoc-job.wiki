Most MetriDoc projects consist of a job and optionally some kind of view.  The jobs are written in groovy and ran by the MetriDoc command line interface or with straight groovy, while the views are grails plugins.  Metridoc makes no assumptions about how the data is viewed, so the views provided in our repository should be considered more as examples / optional as opposed to the authoritative view of MetriDoc data.  Additionally, some of the views are fairly Penn specific and may require some programmatic intervention to install in other institutions.  Since metridoc generally targets a relational database as its ultimate destination, any technology can be used to display and output the data.

### Requirements ###
* Java 7

### Recommended ###
* nix system
* MySql as target database

Some effort has been put into testing MetriDoc on Windows.  It does build and pass all unit tests, but has not been used in production.  In theory MetriDoc, can consume and populate any database, but the code has only been run on MySql and H2 (for testing only) as the target databases, so mileage may vary.  

#### Current State of Code

Right now we are in the process of moving all MetriDoc code to github and consolidating it into 2 repositories.  If you look in the [repo](http://github.com/metridoc) you will see more than 2 repositories.
Our short term goal is to get all repos related to the command line tool (prepended with `metridoc-job-`) into [metridoc-job](http://github.com/metridoc/metridoc-job) and all views / grails code (prepended with `metridoc-grails-`) under [metridoc-grails](http://github.com/metridoc/metridoc-grails).  That said the core libraries for the command line utility has been fully migrated under `metridoc-job` and can be used now.  If you are using a legacy part of MetriDoc that has recently migrated into this setup, you can access the version before the migration at `http://github.com/metridoc-archives`.

#### Installing MetriDoc Command Line Tool

If you have access to a bash enabled terminal, you can call `curl -s https://raw.githubusercontent.com/metridoc/metridoc-job/master/install-mdoc.sh | sh`.  This will download and install the command line utility under `HOME/.metridoc/cli`.  Going forward, you can use this script to upgrade metridoc as well.  So instead of coming here to copy and paste the curl command, you could put the following into you `.bash_profile`

```bash
function upgradeMetridoc {
	curl -s https://raw.githubusercontent.com/metridoc/metridoc-job/master/install-mdoc.sh | sh
}
```

If you would prefer to use the binary, you can download the binary distribution from bintray [here](https://bintray.com/upennlib/metridoc-distributions) or build the project directly.  To build the command line utility, issue the following commands:

```bash
git clone https://github.com/metridoc/metridoc-job.git
cd metridoc-job
./gradlew installApp
```  

After running these steps, the command line utility will be available in `metridoc-job-cli/build/install/mdoc`.  Set your PATH variable to `build/install/mdoc/bin` and you will be ready to go.

To make sure mdoc is working simply type `mdoc` on the command line.  You should get some usage information.  

#### Running a Script

`mdoc` is nothing more than a groovy wrapper with some extra libraries.  So anything you can do in groovy you can do in with `mdoc`.  Therefore the simplest hello world script would be `println "Hello World"`.  Assuming you put this into the file `hello.groovy`, you could run `mdoc hello.groovy`.  Since mdoc can run remote scripts, you can also run 

`mdoc https://raw.githubusercontent.com/metridoc/metridoc-job/master/metridoc-job-cli/src/recipes/basics/Hello.groovy`

#### Steps

Most jobs consist of 1 or more steps.  Each step consists of a name, description, optional dependencies and a block of code.  When chained together, the steps create a pipeline of work.  

```groovy
//mdoc https://raw.githubusercontent.com/metridoc/metridoc-job/master/metridoc-job-cli/src/recipes/basics/Steps.groovy

step(foo: "running foo") {
   println "foo has run"
}

step(bar: "running bar", depends: "foo") {
   println "bar has run"
}

runStep("bar")
```

Steps can only be run once, so consider this script:

```groovy
//mdoc https://raw.githubusercontent.com/metridoc/metridoc-job/master/metridoc-job-cli/src/recipes/basics/StepsDeps.groovy

step(foo: "running foo") {
   println "foo has run"
}

step(bar: "running bar", depends: "foo") {
   println "bar has run"
}

step(foobar: "running foobar", depends: ["foo", "bar"]) {
   println "foobar has run"
}

runStep("foobar")
```

running the script will produce output similar to:

```
13:08:20 INFO  - Running StepsDeps.groovy at Thu Jan 30 13:08:20 EST 2014
13:08:20 INFO  - profiling [running foobar] start
13:08:20 INFO  - profiling [running foo] start
foo has run
13:08:20 INFO  - profiling [running foo] finished 0:00:00.002
13:08:20 INFO  - profiling [running bar] start
bar has run
13:08:20 INFO  - profiling [running bar] finished 0:00:00.001
foobar has run
13:08:20 INFO  - profiling [running foobar] finished 0:00:00.010
13:08:20 INFO  - Finished running StepsDeps.groovy at Thu Jan 30 13:08:20 EST 2014
```

Despite foobar and bar both depending on foo, foo only ran once.  Say foo needed to be called again despite already running.  To do this, you can grab the step directly from the [StepManager](https://github.com/metridoc/metridoc-job/blob/master/metridoc-job-core/src/main/groovy/metridoc/core/StepManager.groovy) by writing `manager.stepMap.foo.call()`.  

#### Configuration

a `configure()` method is provided to load the default configuration at `~/.metridoc/MetridocConfig.groovy` and parse any command line arguments.

```groovy
//mdoc https://raw.githubusercontent.com/metridoc/metridoc-job/master/metridoc-job-cli/src/recipes/basics/CommandLine.groovy --foo --bar=bam nonFlagParam

configure()

println argsMap.foo
println argsMap.bar
println argsMap.params
```

Assuming you run the script with ` --foo --bar=bam nonFlagParam` output should be something similar to

```
13:30:57 INFO  - Running CommandLine.groovy at Thu Jan 30 13:30:57 EST 2014
true
bam
[nonFlagParam]
13:30:59 INFO  - Finished running CommandLine.groovy at Thu Jan 30 13:30:59 EST 2014
```
 
Frequently a metridoc job will connect to a database.  Normally the connection params will come from `~/.metridoc/MetridocConfig.groovy`.  The format for configuring a data source follows the grails [conventions](http://grails.org/doc/latest/guide/conf.html#dataSource).  Assuming the config contains

```groovy
dataSource {
   username = "sa"
   password = ""
   url = "jdbc:h2:mem:devDb;MVCC=TRUE;LOCK_TIMEOUT=10000"
   driverClassName = "org.h2.Driver"
}
```

the script will contain a `dataSource` and `sql` variable which are instances of [DataSource](http://docs.oracle.com/javase/7/docs/api/javax/sql/DataSource.html) and [Sql](http://groovy.codehaus.org/api/groovy/sql/Sql.html) respectively.  You can also have more than one database configured by appending `dataSource` with an underscore and the name.  Assuming you have

```groovy
dataSource_foo {
   username = "sa"
   password = ""
   url = "jdbc:h2:mem:devDb;MVCC=TRUE;LOCK_TIMEOUT=10000"
   driverClassName = "org.h2.Driver"
}
```         

the variable dataSource_foo and sql_foo will be created.  Just like grails, and groovy in general, the configuration also supports environments.  For instance

```groovy

environments {

  development {
    dataSource {
      username = "sa"
      password = ""
      url = "jdbc:h2:mem:devDb;MVCC=TRUE;LOCK_TIMEOUT=10000"
      driverClassName = "org.h2.Driver"
    }
  }

  production {
    dataSource {
      username = "admin"
      password = ""
      url = "jdbc:h2:mem:productionDb;MVCC=TRUE;LOCK_TIMEOUT=10000"
      driverClassName = "org.h2.Driver"
    }
  }  
}

```

When running a job, the environment can be triggered with the `--env=<environment>` flag.  Since production and development are so common, `--env=prod` and `--env=dev` shortcuts are available.  If you want to use another config file to override the default one, use `--config=<path to config>`.  If you don't want to use the default config file, simply pass `--mergeMetridocConfig=false`.  And finally, you can override any argument on the command line by doing something like `--config.dataSource.username=bob`.

#### Next Steps

Checkout the [[Scripting API]] for all other methods available to a script and then checkout [[Going Beyond Scripts]]   