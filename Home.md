Mikron is a minimalistic general purpose IoC container for dependency injection and externalized configuration management for Java. The framework allows you to harness the convenience of dependency injection and configuration management. Mikron enabled applications to instantiate an IoC container at start-up. Managed objects reside in the IoC container and wired together by dependency injection. To create a managed instance, you must first declare it by annotating classes with the [@Managed](https://reevik.github.io/mikron/net/reevik/mikron/annotation/Managed.html) annotation, whose instance the life-cycle is under the control of the container. 

To start using Mikron, you can add the Maven dependency into your project:

```xml  
  <dependency>  
    <groupId>net.reevik</groupId>  
    <artifactId>mikron</artifactId>  
    <version>${latest}</version>  
  </dependency>  
```

## Mikron Application

By using [@ManagedApplication](https://reevik.github.io/mikron/net/reevik/mikron/annotation/ManagedApplication.html) on the classes which contains the main method, we declare a Mikron application. The annotation takes a list of Java packages as parameter, where managed instances are to be scanned by the IoC container:

```java
@ManagedApplication(packages = {"your.package.to.scan"})
public class MainApplication {
}
```

You should either set the exact package name where the managed instances will be looked up, the scan is not recursive, but you can use "\*" wildcard to initiate a recursive search, e.g., "net.reevik.foo.\*".


## Application Context

Mikron applications must instantiate Mikron context, that is the IoC container, where managed instances reside. The context scans through the packages for managed objects on start-up, which are declared in the [@ManagedApplication](https://reevik.github.io/mikron/net/reevik/mikron/annotation/ManagedApplication.html). The factory method, [MikronContext#init()](https://reevik.github.io/mikron/net/reevik/mikron/ioc/MikronContext.html#init(java.lang.Class)) must take the class file, which is annotated with [@ManagedApplication](https://reevik.github.io/mikron/net/reevik/mikron/annotation/ManagedApplication.html), as a parameter so that it can access the package list:

```java
  public static void main(String[] args) {
    Optional<AnnotatedManagedClass> instance;
    try (MikronContext context = MikronContext.init(MainApplication.class)) {
      instance = context.getInstance(AnnotatedManagedClass.class.getName());
    } catch (Exception e) {
      throw new RuntimeException(e);
    }
  }
```

The context controls the managed object's life-cycle, i.e., it creates, initializes and eventually destroys them. As you may notice, the MikronContext implements AutoCloseable interface. If the IoC container gets closed, the managed instances will be destroyed. You can also access managed objects by calling [MikronContext#getInstance()](https://reevik.github.io/mikron/net/reevik/mikron/ioc/MikronContext.html#getInstance(java.lang.String)).

## Managed Objects

Managed instances are declared by using [@Managed](https://reevik.github.io/mikron/net/reevik/mikron/annotation/Managed.html) annotation on classes. By doing so, you make them candidates for the managed object scanner. Let's take a look at the following example:

```java
@Managed
public class ManagedObject {

  @Wire
  private ManagedDependency managedDependency;
}
```

Whenever the MikronContext detects a managed object definitions, it creates a new instance by calling the default constructor by default. The managed object must be within one of the packages, which are declared in [@ManagedApplication](https://reevik.github.io/mikron/net/reevik/mikron/annotation/ManagedApplication.html). You can also utilize the constructor injection and define your constructor with parameters annotated with [@Wire](https://reevik.github.io/mikron/net/reevik/mikron/annotation/Wire.html) annotation:

```java
@Managed
public record Foo(Bar bar) {

  @Prefer
  public Foo(@Wire Bar bar) {
    this.bar = bar;
  }
}

```

If multiple constructors are defined, to eliminate confusion, you must mark the constructor with [@Prefer](https://reevik.github.io/mikron/net/reevik/mikron/annotation/Prefer.html), which is to be called by the context during object creation. As demonstrated by the example above, the constructor parameters can be annotated with [@Wire](https://reevik.github.io/mikron/net/reevik/mikron/annotation/Wire.html) annotation. The IoC container will inject managed objects while creating a new instance. You can also use [@Wire](https://reevik.github.io/mikron/net/reevik/mikron/annotation/Wire.html) annotation to declare dependency injection points on class fields, where others managed objects get injected. If the dependency cannot be found or out of the scope, the field remains `null`. 

Only concrete classes can be declared as managed. You can define injection points on abstract classes though, but abstract classes themselves may not be managed instances, rather the concrete classes implementing the abstract ones. 

### Static vs. Dynamic Binding

Managed objects can be wired into the injection points either by static or dynamic wiring. If otherwise not declared, @Wire annotation creates a static binding between the objects. In other words, the dependency injection happens once the dependency graph first created. If the class field is accessed, the same wired object will be returned. 

Dynamic wiring happens every time the injection point is accessed. The wiring point returns a brand-new instance:

```java
@Managed
public class ManagedInstance {

  @Dynamic
  @Wire(name = "ManagedDependency")
  private IDynamicManagedDependency dynamicDependency;

  @Wire(name = "ManagedDependency")
  private IDynamicManagedDependency staticDependency;

}
```

Mikron activates dynamic-proxies under the hood, to proxy the dependency access by using a factory, which instantiates new object instances. Therefore, it is required to use interfaces on the injection point. Since multiple types may implement the same interface, it is also important to use qualifiers in @Wire annotation and named managed instances:

```java
@Managed(name = "ManagedDependency")
public class DynamicManagedDependency implements IDynamicManagedDependency {

  @Override
  public IDynamicManagedDependency execute() {
    return this;
  }
}

```
 
## Configuration Management for Managed Objects

Managed objects may require externalized configurations, e.g., in property files. You can create property files containing configurations for the manage instances, which can be injected into "Configurable" class fields: 

```java
package net.reevik.example;

// imports statements

@Managed
public class ConfigurableManagedObject {

  @Configurable(name = "config.temp")
  private Integer temperature;

  public Integer getTemperature() {
    return temperature;
  }
}
```

If there is a property-file in the classpath with the name "**net.reevik.example.ConfigurableManagedObject.properties**" containing the configuration property,

```
config.temp=42
```

The value "42" will be set to the temperature field. The name of the property-file must consist of the package and the class name, e.g.,  `<package name>.<class name>.properties`.

## Testing with Mikron

You can also use the IoC container in your unit and integration tests:

```java
@ManagedApplication(packages = {"com.foo.*"})
@ManagedTest
public class ExtensionBindingTest {

  @Wire
  private ExtensionManagedInstance extensionManagedInstance;

  @Test
  void testContextBinding() {
    assertThat(extensionManagedInstance).isNotNull();
  }
}
```
To enable the Mikron in a unit test, you must use [@ManagedApplication](https://reevik.github.io/mikron/net/reevik/mikron/annotation/ManagedApplication.html) and the packages as parameter, which need to be scanned, and [@ManagedTest](https://reevik.github.io/mikron/net/reevik/mikron/annotation/ManagedTest.html) to activate the unit test extension.
