A service is nothing more than a class with a no arg constructor.  To use a service in `mdoc`, use the `includeService` method.  By doing this, the class will be instantiated while injecting other services, command line arguments and configuration parameters. This will allow you to overwrite default values instantiated in the service. `steps` can also be created instead of creating them in the root script.  Consider the service

```groovy
package bar

import metridoc.core.Step

class Bar {
	boolean barFlag = false

	String baz = "not set"

	@Step(description = "runs bar")
	void runBar() {
		if(barFlag) {
			println "barFlag was set"
		} 
		else {
			println "barFlag was not set"
		}

		println "value of baz is [$baz]"
	}
}
```

and its usage in the root script

```
configure()

println "hello from foo"

includeService(bar.Bar)

runStep("runBar")
```

if I run `mdoc .` with no arguments, I would get something like

```
10:58:43 INFO  - checking if [/Users/tbarker/IdeaProjects/metridoc-job/metridoc-job-cli/src/recipes/beyondScripts/metridoc-job-foo] has mdoc directory
10:58:43 INFO  - Running ./src/main/groovy/foo.groovy at Wed Feb 05 10:58:43 EST 2014
hello from foo
10:58:46 INFO  - profiling [runs bar] start
barFlag was not set
value of baz is [not set]
10:58:46 INFO  - profiling [runs bar] finished 0:00:00.001
10:58:46 INFO  - Finished running ./src/main/groovy/foo.groovy at Wed Feb 05 10:58:46 EST 2014
```

But say I run `mdoc . -barFlag --baz=foobar`, I would get something like

```
10:59:14 INFO  - checking if [/Users/tbarker/IdeaProjects/metridoc-job/metridoc-job-cli/src/recipes/beyondScripts/metridoc-job-foo] has mdoc directory
10:59:14 INFO  - Running ./src/main/groovy/foo.groovy at Wed Feb 05 10:59:14 EST 2014
hello from foo
10:59:17 INFO  - profiling [runs bar] start
barFlag was set
value of baz is [foobar]
10:59:17 INFO  - profiling [runs bar] finished 0:00:00.002
10:59:17 INFO  - Finished running ./src/main/groovy/foo.groovy at Wed Feb 05 10:59:17 EST 2014
```

By using `bar.Bar` this way, I have separated out the job logic (including steps) from the script.

#### More on steps

Steps in a service can have dependencies just like their scripting version.  Within the scripting annotation, simply add `depends=["step1", "step2"]`.  Instead of using the method name as the step name, you can specify a name with the name variable set in the @Step annotation.

#### More on injection

Annotations can be used to customize injection.  Applying [InjectArg](../blob/master/metridoc-job-core/src/main/groovy/metridoc/core/InjectArg.groovy) to a field allows a job to change the name of what cli or config params apply to the service.

##### InjectArg reference
* _cli_ - name of the cli variable to use
* _config_ - name of the config variable to use.  For instance, applying `foo.bar` to `barFlag` would allow for injecting the value for `foo.bar` in `MetridocConfig.groovy` 
* _injectByName_ - defaults is true.  Means if `cli` or `config` are not specified, then inject by name.  If set to false then injection will only occur if `cli` or `config` are specified.
* _ignore_ - default is false.  If true, injection is turned off.

So changing the example above, we could have

```groovy
package bar

import metridoc.core.Step

class Bar {
	@InjectArg(cli = "fooFlag", config = "foo.fooFlag")
        boolean barFlag = false

        @InjectArg(config = "foo.baz")
	String baz = "not set"

	@Step(description = "runs bar")
	void runBar() {
		if(barFlag) {
			println "barFlag was set"
		} 
		else {
			println "barFlag was not set"
		}

		println "value of baz is [$baz]"
	}
}

```

To set `barFlag`, we now have to use `-fooFlag` instead of `-barFlag` on the command line.  In `MetridocConfig.groovy`, we would use `foo.fooFlag` instead of `barFlag`.

Now say you wanted to namespace a variable so all configurations start with foo, which would lead to something like this in your `MetridocConfig.groovy` file:

```groovy
foo {
  arg1 = 1
  arg2 = 2
  arg3 = 3
}
```

This means you have to specify the _config_ for [InjectArg](../blob/master/metridoc-job-core/src/main/groovy/metridoc/core/InjectArg.groovy) for every variable.  To get around this, use [InjectArgBase](../blob/master/metridoc-job-core/src/main/groovy/metridoc/core/InjectArgBase.groovy) at the top of the class.  Say we wanted to namespace all the variables for `Bar` with foo.  To do this we would do something like this:

```groovy
@InjectArgBase("foo")
class Bar {
	boolean barFlag = false

	String baz = "not set"

	@Step(description = "runs bar")
	void runBar() {
		if(barFlag) {
			println "barFlag was set"
		} 
		else {
			println "barFlag was not set"
		}

		println "value of baz is [$baz]"
	}
}
```

Services are also injected into other services as well.  So assume you call `includeService` on this class

```groovy
class Foo {
  Bar bar
}
```

Bar will be injected into foo.  Also, `includeService` looks back at other services that have already been instantiated and injects and new services.

Checkout [[Available Services]] for all services that are available out of the box.
