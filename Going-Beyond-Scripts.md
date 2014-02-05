Scripts can get you a long way, but sometimes you have a large job that requires more structure and unit tests.  To get started with a larger job, run the following:

```bash
git clone -bmetridoc-job-template https://github.com/metridoc/metridoc-job.git && \
(cd metridoc-job && git remote rm origin)
```

Rename metridoc-job with whatever name you would want for the job.  The convention is `metridoc-job-<job name>`.  The file structure of the project should look something like:

```
.
├── README
├── README.md
├── build.gradle
├── gradle
│   └── wrapper
│       ├── gradle-wrapper.jar
│       └── gradle-wrapper.properties
├── gradle.properties
├── gradlew
├── gradlew.bat
└── src
    ├── main
    │   └── groovy
    │       └── metridoc.groovy
    └── test
        └── groovy
            └── SomeSpec.groovy
```  

The job uses [gradle](http://www.gradle.org/) as the build tool.  You don't actually have to download it since a bash and bat wrapper have been provided.  If you have a *nix system simply run `./gradlew --daemon compileGroovy`, and the correct version of gradle will be downloaded for you.  The [spock](http://docs.spockframework.org/en/latest/) testing framework is also configured for you, but you can use plain junit as well.  `mdoc` leverages gradle for IDE integration and unit testing, and is not required to run a job.

The entry into the job is the `metridoc.groovy` file.  You also have the option of naming the file based on the name of the top level directory.  Assuming you named the root directory `metridoc-job-foo`, the script could be named `foo.groovy`.  The script works the same as discussed in [[Getting Started]], but now a job author can add classes in under the `groovy` directory as well.

#### Running the job

To run the job simply navigate to the root directory and run `mdoc .`.  If you want to access the job aywhere, you can install it by calling `mdoc install .`.  This will put the job under `~/.metridoc/jobs`.  Assuming the root directory is named `metridoc-job-foo`, one can now run the job anywhere by simply running `mdoc foo`.  You can also install jobs remotely if they are in a zip file, just supply a url to the zip file.  If the zip file has multiple jobs in it, then you can specify a path as well. Running

```
mdoc install http://foo.com/foo.zip metridoc-job-bar
```

would install the job bar located at in the metridoc-job-bar directory of the zip file.  Redirects do not work.  It is recommended to first download it then install it directly, ie `mdoc install foo.zip metridoc-job-bar`.

#### Add README

At the root of the job is a README file.  You can use this to document the job which will be outputted by running `mdoc help .`  if you are in the job directory, or `mdoc help foo` if the job is installed. 

#### Add Global jars

You will likely have to add libraries to the classpath, most likely database drivers.  After downloading a jar, you can add it to the classpath by putting it in one of three places: `~/.groovy/lib`, `~/.metridoc/lib` or `~/.metridoc/drivers`.  You can also use the `-lib=/some/path` job option, where all jars under the specified directory will be added. 

#### Dependencies

`mdoc` includes a lot of libraries for various tasks.  All of them are listed here: [[Job Dependencies]].  If you can't find something you are looking for, `mdoc` supports [Groovy Grape](http://groovy.codehaus.org/Grape) in the root script.  Say you wanted to use the [wslite](https://github.com/jwagenleitner/groovy-wslite) library, you can add

```
@Grab(group='com.github.groovy-wslite', module='groovy-wslite', version='0.8.0')
import wslite.rest.*
```   

to the top of the root script.

For more features, go to [[Creating Services]], [[Available Services]] and [[Streaming API]]



