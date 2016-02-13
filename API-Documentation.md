# Documentation
The api documentation is available at http://salsa-w.github.io/M-SALSA/apidocs

The documentation is generated from the Java code using **Javadoc**

## Documentation Generation
To generate the documentation download the source code and from root folder use the Maven goal [javadoc:aggregate](https://maven.apache.org/plugins/maven-javadoc-plugin/aggregate-mojo.html).

The Maven invocation will use the [Apache Maven Javadoc Plugin](https://maven.apache.org/plugins/maven-javadoc-plugin/)

Example of Maven code:
```mvn
mvn javadoc:aggregate
``` 
