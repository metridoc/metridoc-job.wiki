## [metridoc-job](http://github.com/metridoc/metridoc-job)

At the root of the project, you have `gradlew`.  This is a bash script that will install and run gradle for you in addition to running the tests.  

**Unit Tests**

To run unit tests, either go into the test in Intellij, or run `./gradlew --daemon test`.  If you want to run a single test on the command line, do `./gradlew --daemon test -Dtest.single=<test name>`.

**Integrated Tests**

Currently `metridoc-job-cli` is the only module that has integrated tests.  To run an integrated test in Intellij, first run `./gradlew --daemon installApp`, then go into the file and run the test normally.  You may also have to mark the groovy directory as a test root.  To run the integrated tests at the command line, do `./gradlew --daemon integTests`.  To run a single test do `./gradlew --daemon integTests -DintegTests.single=<test name>`.

**Building the CLI tool**

If you would rather use the command line utility in its current form, you can run `./gradlew --daemon installApp`.  Then to run the binary, simply do `./metridoc-job-cli/build/install/mdoc/bin/mdoc <options>`.