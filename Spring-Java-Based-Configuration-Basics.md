I list out some of annotations which have used for Java based container configuration.
* `@Configuration` -  Annotating a class with @Configuration indicates that its primary purpose is as a source of bean definitions. Furthermore, @Configuration classes allow inter-bean dependencies to be defined by simply calling other @Bean methods in the same class.
*  `@Bean` - The @Bean annotation is used to indicate that a method instantiates, configures and initializes a new object to be managed by the Spring IoC container. For those familiar with Spring’s <beans/> XML configuration the @Bean annotation plays the same role as the <bean/> element
*  `@Import`- Much as the <import/> element is used within Spring XML files to aid in modularizing configurations, the @Import annotation allows for loading @Bean definitions from another configuration class,
*  `@ComponentScan()` - To enable component scanning, just annotate your @Configuration class. Scan starts from base package and registers all controllers, repositories, service, beans, etc.

Compare XML tags with Java Annotations
* `<context:component-scan/> -  @ComponentScan()` 
* `<mvc:annotation-driven/> - @EnableWebMvc`
* `Spring config file(<servlet-name>-servlet.xml) - @Configuration` 
* `<bean> - @Bean`
* `<import/> - @Import `

It's easy to understand if we compare XML based configuration with java based configuration.
### Java based configuration using `@Configuration` anotation
The simplest possible `@Configuration` class would read as follows:
```java
@Configuration
public class AppConfig {
        @Bean
        public MyService myService() {
                return new MyServiceImpl();
        }
}
```
The `AppConfig `class above would be equivalent to the following Spring <beans/> XML:
```xml
<beans>
        <bean id="myService" class="com.acme.services.MyServiceImpl"/>
</beans>
```
### How to use Java based configuration using application context
In much the same way that Spring XML files are used as input when instantiating a `ClassPathXmlApplicationContext`, `@Configuration` classes may be used as input when instantiating an `AnnotationConfigApplicationContext`. This allows for completely XML-free usage of the Spring container:
```java
public static void main(String[] args) {
        ApplicationContext ctx = new AnnotationConfigApplicationContext(AppConfig.class);
        MyService myService = ctx.getBean(MyService.class);
        myService.doStuff();
}
```
### How to enable component scanning in Java based configuration?
```java
@Configuration
@ComponentScan("com.mycompany.project")
public class AppConfiguration {

}
```
The equivalent XML based configuration is:
```xml
<beans>
        <context:component-scan base-package="com.mycompany.project"/>
</beans>
```
In the example above, the `com.mycompany.project` package will be scanned, looking for any @Component-annotated classes, and those classes will be registered as Spring bean definitions within the container.
AnnotationConfigApplicationContext exposes the scan(String…​) method to allow for the same component-scanning functionality: 
```java
public static void main(String[] args) {
        AnnotationConfigApplicationContext ctx = new AnnotationConfigApplicationContext();
        ctx.scan("com.acme");
        ctx.refresh();
        MyService myService = ctx.getBean(MyService.class);
}
```
## Annotations in detail
### Using the @Bean annotation
* `@Bean` is a method-level annotation and a direct analog of the XML <bean/> element. The annotation supports some of the attributes offered by <bean/>, such as: init-method, destroy-method, autowiring and name.
* You can use the @Bean annotation in a @Configuration-annotated or in a @Component-annotated class.
**Declaring a bean**

To declare a bean, simply annotate a method with the @Bean annotation. You use this method to register a bean definition within an ApplicationContext of the type specified as the method’s return value. By default, the bean name will be the same as the method name. The following is a simple example of a @Bean method declaration:
```java
@Configuration
public class AppConfig {

        @Bean
        public TransferService transferService() {
                return new TransferServiceImpl();
        }

}
```
 The preceding configuration is exactly equivalent to the following Spring XML:
```xml
<beans>
        <bean id="transferService" class="com.acme.TransferServiceImpl"/>
</beans>
```
**Bean dependencies**

A @Bean annotated method can have an arbitrary number of parameters describing the dependencies required to build that bean. For instance if our TransferService requires an AccountRepository we can materialize that dependency via a method parameter:
```java
@Configuration
public class AppConfig {

        @Bean
        public TransferService transferService(AccountRepository accountRepository) {
                return new TransferServiceImpl(accountRepository);
        }

}
```
The resolution mechanism is pretty much identical to constructor-based dependency injection.
**Bean life cycle methods**

The @Bean annotation supports specifying arbitrary initialization and destruction callback methods, much like Spring XML’s init-method and destroy-method attributes on the bean element:
```java
public class Foo {
        public void init() {
                // initialization logic via xml config
        }
}

public class Bar {
        public void cleanup() {
                // destruction logic via xml config
        }
}

@Configuration
public class AppConfig {

        @Bean(initMethod = "init")
        public Foo foo() {
                return new Foo();
        }

        @Bean(destroyMethod = "cleanup")
        public Bar bar() {
                return new Bar();
        }

}
```
**Specifying bean scope**
**Using the @Scope annotation**

You can specify that your beans defined with the @Bean annotation should have a specific scope. You can use any of the standard scopes specified in the Bean Scopes section.
The default scope is singleton, but you can override this with the @Scope annotation:
```java
@Configuration
public class MyConfiguration {

        @Bean
        @Scope("prototype")
        public Encryptor encryptor() {
                // ...
        }
}
```
**Customizing bean naming**

By default, configuration classes use a @Bean method’s name as the name of the resulting bean. This functionality can be overridden, however, with the name attribute.
```java
@Configuration
public class AppConfig {

        @Bean(name = "myFoo")
        public Foo foo() {
                return new Foo();
        }

}
```
**Bean aliasing**

As discussed in Naming beans, it is sometimes desirable to give a single bean multiple names, otherwise known as bean aliasing. The name attribute of the @Bean annotation accepts a String array for this purpose.
```java
@Configuration
public class AppConfig {

        @Bean(name = { "dataSource", "subsystemA-dataSource", "subsystemB-dataSource" })
        public DataSource dataSource() {
                // instantiate, configure and return DataSource bean...
        }

}
```
**Injecting inter-bean dependencies**

When @Beans have dependencies on one another, expressing that dependency is as simple as having one bean method call another:
```java
@Configuration
public class AppConfig {
        @Bean
        public Foo foo() {
                return new Foo(bar());
        }

        @Bean
        public Bar bar() {
                return new Bar();
        }
}
```
In the example above, the foo bean receives a reference to bar via constructor injection.

## Using the @Configuration annotation
`@Configuration` is a class-level annotation indicating that an object is a source of bean definitions. `@Configuration` classes declare beans via public `@Bean` annotated methods. Calls to `@Bean` methods on `@Configuration` classes can also be used to define inter-bean dependencies. See Basic concepts: `@Bean` and `@Configuration` for a general introduction.
Injecting inter-bean dependencies
When `@Beans` have dependencies on one another, expressing that dependency is as simple as having one bean method call another:
```java
@Configuration
public class AppConfig {

        @Bean
        public Foo foo() {
                return new Foo(bar());
        }

        @Bean
        public Bar bar() {
                return new Bar();
        }

}
```
In the example above, the foo bean receives a reference to bar via constructor injection.

## Using the @Import annotation
Much as the `<import/>` element is used within Spring XML files to aid in modularizing configurations, the `@Import` annotation allows for loading `@Bean` definitions from another configuration class:
```java
@Configuration
public class ConfigA {

         @Bean
        public A a() {
                return new A();
        }

}

@Configuration
@Import(ConfigA.class)
public class ConfigB {

        @Bean
        public B b() {
                return new B();
        }

}
```
 Now, rather than needing to specify both `ConfigA.class` and `ConfigB.class` when instantiating the context, only ConfigBneeds to be supplied explicitly:
```java
public static void main(String[] args) {
        ApplicationContext ctx = new AnnotationConfigApplicationContext(ConfigB.class);

        // now both beans A and B will be available...
        A a = ctx.getBean(A.class);
        B b = ctx.getBean(B.class);
}
```
This approach simplifies container instantiation, as only one class needs to be dealt with, rather than requiring the developer to remember a potentially large number of @Configuration classes during construction.
