### Constructor-based or setter-based DI?
From spring Framework documentation, 
Since you can mix **constructor-based** and **setter-based** DI, it is a good rule of thumb to use constructors for **mandatory dependencies** and setter methods or configuration methods for **optional dependencies**. Note that use of the `@Required` annotation on a setter method can be used to make the property a required dependency.

The Spring team generally advocates constructor injection as it enables one to implement application components as immutable objects and to ensure that required dependencies are not **null**. Furthermore constructor-injected components are always returned to client (calling) code in a fully initialized state. As a side note, a large number of constructor arguments is a bad code smell, implying that the class likely has too many responsibilities and should be refactored to better address proper separation of concerns.

**Setter injection** should primarily only be used for optional dependencies that can be assigned reasonable default values within the class. Otherwise, not-null checks must be performed everywhere the code uses the dependency. One benefit of setter injection is that setter methods make objects of that class amenable to reconfiguration or re-injection later. Management through JMX MBeans is therefore a compelling use case for setter injection.

Use the DI style that makes the most sense for a particular class. Sometimes, when dealing with third-party classes for which you do not have the source, the choice is made for you. For example, if a third-party class does not expose any setter methods, then constructor injection may be the only available form of DI.

### Handle Circular dependencies
If you use predominantly constructor injection, it is possible to create an unresolvable circular dependency scenario.

**For example:** Class `A` requires an instance of class `B` through constructor injection, and class `B` requires an instance of class `A` through constructor injection. If you configure beans for classes `A` and `B` to be injected into each other, the Spring IoC container detects this circular reference at runtime, and throws a **BeanCurrentlyInCreationException**.
```java
public  class A {
    public A(B b){
       ....
    }
}
public  class B {
    public B(A b){
       ....
    }
}
```
One possible solution is to edit the source code of some classes to be configured by setters rather than constructors. Alternatively, avoid constructor injection and use setter injection only. In other words, although it is not recommended, you can configure circular dependencies with setter injection.

Unlike the typical case (with no circular dependencies), a circular dependency between bean `A` and bean `B` forces one of the beans to be injected into the other prior to being fully initialized itself (a classic chicken/egg scenario).

### Bean Naming Conventions
Every bean has one or more identifiers. These identifiers must be unique within the container that hosts the bean. A bean usually has only one identifier, but if it requires more than one, the extra ones can be considered aliases.

**Bean Naming Conventions**:
The convention is to use the standard Java convention for instance field names when naming beans. That is, bean names start with a lowercase letter, and are camel-cased from then on.

Examples of such names would be (without quotes) 'accountManager', 'accountService', 'userDao', 'loginController', and so forth.

Naming beans consistently makes your configuration easier to read and understand, and if you are using Spring AOP it helps a lot when applying advice to a set of beans related by name.

Reference : https://docs.spring.io/spring/docs/current/spring-framework-reference/core.html#beans-definition

### Customizing the nature of a bean (Lifecycle callbacks)

To interact with the container’s management of the bean lifecycle, you can implement the Spring **InitializingBean** and **DisposableBean** interfaces. The container calls `afterPropertiesSet()` for the former and `destroy(`) for the latter to allow the bean to perform certain actions upon initialization and destruction of your beans.

The JSR-250 `@PostConstruct` and `@PreDestroy` annotations are generally considered best practice for receiving **lifecycle callbacks** in a modern Spring application. Using these annotations means that your beans are not coupled to Spring specific interfaces.

If you don’t want to use the JSR-250 annotations but you are still looking to remove coupling consider the use of **init-method** and **destroy-method** object definition metadata.

### Follow spring standard for Inner class names
If you want to configure a bean definition for a static nested class, you have to use the binary name of the nested class.

For example, if you have a class called `Foo` in the `com.example` package, and this `Foo` class has a static nested class called `Bar`, the value of the 'class' attribute on a bean definition would be
```java
com.example.Foo$Bar
```
Notice the use of the `$` character in the name to separate the nested class name from the outer class name.

### Spring MVC - placing your JSP files in a directory under the 'WEB-INF' directory
As a best practice, we strongly encourage placing your JSP files in a directory under the 'WEB-INF' directory so there can be no direct access by clients.
Example:
```
    │   └── webapp
    │       ├── WEB-INF
    │       │   ├── classes
    │       │   ├── i18n
    │       │   ├── layouts
    │       │   ├── spring
    │       │   │   └── webmvc-config.xml
    │       │   ├── views
    │       │   │   ├── myDomain
    │       │   │   │   ├── create.jsp
    │       │   │   │   ├── list.jsp
    │       │   │   │   ├── show.jsp
    │       │   │   │   └── update.jsp
    │       │   │   ├── dataAccessFailure.jsp
    │       │   │   ├── index.jsp
    │       │   │   ├── resourceNotFound.jsp
    │       │   │   ├── uncaughtException.jsp
    │       │   │   └── views.xml
    │       │   └── web.xml
```

## Project Packaging Structure
In a typical Spring MVC web application, the web application packaging structure may look:

**Production**
* src/main/java – Java Source code packages and classes
* src/main/resources – NON-Java Resources, such as property files and Spring configuration
* src/main/webapp - deployment descriptor(web.xml), WEB-INF, JSP views under WEB-INF folder, static resources.

**Test**

* src/test/java – Test Source code packages and classes
* src/test/resources – NON-Java Resources, such as property files and Spring configuration

```
── pom.xml
└── src
    ├── main
    │   ├── java
    │   │   └── com
    │   │       └── companyname
    │   │           └── projectname
    │   │               ├── domain
    │   │               │   └── MyDomain.java
    │   │               ├── repository
    │   │               │   └── MyDomainRepository.java
    │   │               ├── service
    │   │               │   ├── MyDomainService.java
    │   │               │   └── internal
    │   │               │       └── MyDomainServiceImpl.java
    │   │               └── web
    │   │                   └── MyDomainController.java
    │   ├── resources
    │   │   ├── META-INF
    │   │   │   └── spring
    │   │   │       ├── applicationContext.xml
    │   │   │       └── database.properties
    │   │   ├── logback-access.xml
    │   │   └── logback.xml
    │   └── webapp
    │       ├── WEB-INF
    │       │   ├── classes
    │       │   ├── i18n
    │       │   ├── layouts
    │       │   ├── spring
    │       │   │   └── webmvc-config.xml
    │       │   ├── views
    │       │   │   ├── myDomain
    │       │   │   │   ├── create.jsp
    │       │   │   │   ├── list.jsp
    │       │   │   │   ├── show.jsp
    │       │   │   │   └── update.jsp
    │       │   │   ├── dataAccessFailure.jsp
    │       │   │   ├── index.jsp
    │       │   │   ├── resourceNotFound.jsp
    │       │   │   ├── uncaughtException.jsp
    │       │   │   └── views.xml
    │       │   └── web.xml
    │       ├── images
    │       └── styles
    ├── site
    │   ├── apt
    │   ├── fml
    │   ├── site.xml
    │   └── xdoc
    └── test
        ├── java
        │   └── com
        │       └── companyname
        │           └── projectname
        │               └── service
        │                   └── MyDomainServiceTests.java
        └── resources
            ├── com
            │   └── companyname
            │       └── projectname
            │           └── service
            │               └── MyDomainServiceTests-context.xml
            └── logback-test.xml
```
### Spring Dependencies Management

**1.Keep all versions in properties section, this will make it easier to upgrade and test newer versions.**
```xml
<properties>
    <spring.data.jpa.version>1.2.0.M1</spring.data.jpa.version>
    <spring.security.version>3.1.1.RELEASE</spring.security.version>
    <spring.version>4.3.7.RELEASE</spring.version>
</properties>
```
**2.Dependency Management section controls transitive dependencies**

USE Maven’s <DependencyManagement> section to control implicit and explicit versions! Transitive dependencies will be resolved by those included in this section.

```xml
<dependencyManagement>
<dependencies>
     <dependency>
        <groupId>org.springframework.data</groupId>
        <artifactId>spring-data-jpa</artifactId>
        <version>${spring.data.jpa.version}</version>
      </dependency>
      <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-beans</artifactId>
        <version>${spring.version}</version>
      </dependency>
      <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
        <version>${spring.version}</version>
      </dependency>
      <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-web</artifactId>
        <version>${spring.version}</version>
      </dependency>
      <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-webmvc</artifactId>
        <version>${spring.version}</version>
      </dependency>
      <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-core</artifactId>
        <version>${spring.version}</version>
        <exclusions>
          <exclusion>
            <groupId>commons-logging</groupId>
            <artifactId>commons-logging</artifactId>
          </exclusion>
        </exclusions>
      </dependency>
      <dependency>
</dependencies>
</dependencyManagement>
```
**3.All plugins defined with versions in Plugin Management section**

```xml
 <pluginManagement>
      <plugins>
        <plugin>
          <groupId>org.apache.maven.plugins</groupId>
          <artifactId>maven-antrun-plugin</artifactId>
          <version>${maven.ant.plugin}</version>
        </plugin>
        <plugin>
          <groupId>org.apache.maven.plugins</groupId>
          <artifactId>maven-deploy-plugin</artifactId>
          <version>${maven.deploy.plugin}</version>
        </plugin>
        <plugin>
          <groupId>org.apache.maven.plugins</groupId>
          <artifactId>maven-jar-plugin</artifactId>
          <version>${maven.jar.plugin}</version>
        </plugin>
 </plugins>
</pluginManagement>
```
**4. Enforcer plugin stops build for incompatible dependencies**

The Enforcer plugin provides goals to control certain environmental constraints such as Maven version, JDK version and OS family along with many more built-in rules and user created rules.
Link to plugin here:[Maven Enforcer Plugin](https://maven.apache.org/enforcer/maven-enforcer-plugin/)

**5. DO include version numbers for ALL plugins! Do not rely on Maven’s built in Super Pom plugin versions!**

### Best Practices for Spring Xml-based Configuration
* DO NOT use version numbers with the Spring schema namespaces
* Always use the classpath:/ prefix for consist-resource referencing
* Always use a single XML config file to bootstrap the application or tests
* Use the XML “id” attribute to identify a bean
* Use Constructor injection to promote thread safety
* Use Properties for configurable resources
* DO NOT use the SysOutOverSLF4J for anything other than migration

Reference : https://dzone.com/articles/enterprise-spring-framework

## Spring Best Practices for Writing Configuration Files
### No version numbers in schema references
Avoid version number in schema references. Example:with version number
```xml
// Avoid
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:aop="http://www.springframework.org/schema/aop" xsi:schemaLocation="
        http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.4.0.xsd
        http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop.4.0.xsd"> 
         <!-- bean definitions here -->
</beans
```
Without version number
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:aop="http://www.springframework.org/schema/aop" xsi:schemaLocation="
        http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/aop http://www.springframework.org/schema/aop/spring-aop.xsd"> 
         <!-- bean definitions here -->
</beans
```
Spring automatically picks the highest version available from the project dependencies (jars). Also, as the project evolves and the Spring version will be updated, we won’t have to maintain all the XML config files to see the new features.

### Always use classpath prefix
When importing resources, XML config, properties, etc. Always use the `classpath:` or `classpath*:` prefix. This provides consistency and clarity to the location of the resource. Not every feature of Spring behaves the same, classpath: guarantees consistency.

The classpath is determined by the build tool and IDE. Usually this is **src/main/java** for java code, **src/main/resources** for non-java dependencies and for tests, **src/test/java** for java code and **src/test/resources** for non-java resources.

**Example:** applicationContext.xml
```xml
<!-- Always use classpath: prefix-->
<import resource="classpath:/META-INF/spring/applicationContext-security.xml"/>
```
### Always externalize properties
Often there are multiple configuration parameters related to runtime of application. They are passed to bean definitions in bean configuration context file. DO not hard code them in config file. Instead externalize them to some properties file(s).

Better group them in separate files based on their usage or module i.e. all JDBC datasource related properties in jdbc.properties file.
**Example:** applicationContext.xml file
```xml
<bean id="abstractDataSource" class="org.apache.commons.dbcp.BasicDataSource"
        destroy-method="close"
        p:driverClassName="${jdbc.driverClassName}"
        p:username="${jdbc.username}"
        p:password="${jdbc.password}" />
```
and properties file is:

**Example:** jdbc.properties file
```properties
jdbc.driverClassName=com.mysql.jdbc.Driver
jdbc.username=root
jdbc.password=password
```
### Split Spring Configuration file into multiple files
It is best practice to split the Spring Configuration file into multiple files and use `<import />` tag to import multiple files into main file.
Example: XML-based spring configuration
Let's consider **DispatcherServlet**, look for a file named [servlet-name]-servlet.xml in the WEB-INF directory of your web application is main file.
You can import other configuration files into **dispatcher-servlet.xml**:
```xml
<beans>
  <bean id="bean1" class="..."/>
  <bean id="bean2" class="..."/>

  <import resource="foo-services.xml"/>
  <import resource="foo-persistence.xml"/>
</beans>
```
The @Import annotation provides just this kind of support, and it is the direct equivalent of the <import/> element found in Spring beans XML files.
```java
@Configuration
public class DataSourceConfig {
    @Bean
    public DataSource dataSource() {
        return new DriverManagerDataSource(...);
    }
}

@Configuration
@AnnotationDrivenConfig
@Import(DataSourceConfig.class) // <-- AppConfig imports DataSourceConfig
public class AppConfig extends ConfigurationSupport {
    @Autowired DataSourceConfig dataSourceConfig;

    @Bean
    public void TransferService transferService() {
        return new TransferServiceImpl(dataSourceConfig.dataSource());
    }
}
```
Multiple configurations may be imported by supplying an array of classes to the @Import annotation
```java
@Configuration
@Import({ DataSourceConfig.class, TransactionConfig.class })
public class AppConfig extends ConfigurationSupport {
    // @Bean methods here can reference @Bean methods in DataSourceConfig or TransactionConfig
} 
```  
