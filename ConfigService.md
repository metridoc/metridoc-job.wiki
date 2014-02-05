Although this can be used directly via `includeService`, it is better to simply call `configure()` in the script.  When configure is called, two things happen, all `dataSources` that are configured in `MetridocConfig.groovy` are configured and usable within the script, and the `config` object is created and accessible within the script. To inject a different configuration file, and for more details on `configure()`, see [Getting Started: Configuration](https://github.com/metridoc/metridoc-job/wiki/Getting-started#wiki-configuration).

#### DataSource configuration

Within `MetridocConfig.groovy`, a data source is configured by using the grails http://grails.org/doc/latest/guide/conf.html#wiki-dataSource. The Getting Started [Configuration](Getting-started#wiki-configuration) section has more details.

#### General Configuration 

Besides data sources, you can put in any variable you want into `MetridocConfig.groovy`.  It can be accessed in the script via the `config` variable.  So if you have

```groovy
//MetridocConfig.groovy

foo = "bar"
```

you can access foo simply by calling `config.foo` in the script.  Additionally these args are injectable as well, which is discussed [here](Creating-Services#wiki-more-on-injection).