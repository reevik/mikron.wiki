Mikron is a minimalistic IoC container for dependency injection and externalized configuration management for Java. It allows you to harness the convenience of dependency injection and configuration management. Mikron applications comprise a Mikron context during the start-up, where managed instances reside. A managed instance is an annotated object of which the life-cycle is under the control of the Mikron context. The managed objects will get wired together by dependency injection at injection points.

To start using Mikron, you can add the Maven dependency into your project:

```xml  
  <dependency>  
    <groupId>net.reevik</groupId>  
    <artifactId>mikron</artifactId>  
    <version>${latest}</version>  
  </dependency>  
```

## Mikron Application

By using @ManagedApplication, we declare Mikron applications. The annotation takes a list of packages as parameter, in which the managed instances need to be scanned:

```java
@ManagedApplication(packages = {"your.package.to.scan"})
public class MainApplication {
}
```