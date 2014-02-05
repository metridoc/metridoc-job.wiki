A service is nothing more than a class with a no arg constructor.  To use a service in `mdoc`, use the `includeService` method.  By doing this, the class will be instantiated while injecting other services, command line arguments and configuration parameters.  `steps` can also be created instead of creating them in the root script.

