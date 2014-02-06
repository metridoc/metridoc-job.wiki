[GormService](https://github.com/metridoc/metridoc-job/blob/master/metridoc-tool-gorm/src/main/groovy/metridoc/service/gorm/GormService.groovy) allows a job to use grails' orm [GORM](http://grails.org/doc/latest/guide/GORM.html).  The grails documentation directly applies in `mdoc`, with the exception that transactions have to be directly instantiated and every entity must have the class level annotation @grails.persistence.Entity.  Consider this example

```groovy
import grails.persistence.Entity
import grails.validation.ValidationException
import metridoc.service.gorm.GormService
import metridoc.utils.DataSourceConfigUtil

/**
 * mdoc https://raw.github.com/metridoc/metridoc-job/master/metridoc-job-cli/src/recipes/gorm/basicGormExample.groovy
 */
dataSource = DataSourceConfigUtil.embeddedDataSource

//will used the bound dataSource above.  If not set, it will use the default dataSource defined in
// ~/.metridoc/MetridocConfig.groovy


def service = includeService(GormService)

@Entity
class Foo {
    String bar
}

@Entity
class FooWithConstraints {
    String bar
    int foo
    String baz

    static constraints = {
        bar maxSize: 10
        foo max:15
    }
}

service.enableFor(Foo, FooWithConstraints)

Foo.withTransaction {
    new Foo(bar: "baz1").save()
    new Foo(bar: "baz2").save()
    new Foo(bar: "baz3").save()
    new Foo(bar: "baz4").save()
    log.info "4 foos have been inserted"
}

assert 4 == Foo.count()

FooWithConstraints.withTransaction {
    def invalidFoo = new FooWithConstraints(
            bar: "12345678901",
            foo: 16,
    )

    assert !invalidFoo.save()
    assert !invalidFoo.validate()
    assert "nullable" == invalidFoo.errors.getFieldError("baz").code
    assert "maxSize.exceeded" == invalidFoo.errors.getFieldError("bar").code
    assert "max.exceeded" == invalidFoo.errors.getFieldError("foo").code

    try {
        invalidFoo.save(failOnError: true)
        assert false: "an error should have occurred"
    } catch (ValidationException e) {
        //do nothing
    }

    assert new FooWithConstraints(
            bar: "1234567890",
            foo: 15,
            baz: "boom"
    ).save()
}

assert 1 == FooWithConstraints.count()
log.info "1 fooWithConstraints was inserted"


```

When calling `enableFor`, the entity classes are transformed to work with the database.  In this example we are using an embedded data source.  If we were to call `configure()`, then we could use the default `dataSource`.  When configuring the `dataSource` if you have something like

```groovy
dataSource {
  ...
  dbCreate = "update"
  ...
}
```

then the service will attempt to create / update the database schema.  This is set to `update` by default for the embedded data source.  As discussed before, any write or validation methods require a transaction.  many read operations do not (ie count).

Gorm is handy for updating a few records here and there, but not necessarily handy for large migrations.  For those situations, one should use the `sqletl` component with the [[CamelService]].  That said, GORM can be very handy if you simply want to use entities to auto generate schemas and nothing else.  As long as you are adding columns, tables or indexes, this works pretty well.  If you are changing column names or type constraints, manual intervention may be required.  You could also use other tools for database migrations such as [liquibase](http://liquibase.org).     