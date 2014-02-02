Scripts can get you a long way, but sometimes you have a large job that requires more structure and unit tests.  To get started with a larger job, run the following:

```bash
git clone -bmetridoc-job-template https://github.com/metridoc/metridoc-job.git && \
(cd metridoc-job && git remote rm origin)
```

Rename metridoc-job with whatever name you would want for the job.  The convention is `metridoc-job-<job name>`.  The file structure of teh project should look something like:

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

The job uses [gradle](http://www.gradle.org/) as the build tool.  You don't actually have to download it since a bash and bat wrapper have been provided.  If you have a *nix system simply run `./gradlew --daemon compileGroovy`, and the correct version of gradle will be downloaded for you.  The [spock](http://docs.spockframework.org/en/latest/) testing framework is also configured for you, but you can use plain junit as well.