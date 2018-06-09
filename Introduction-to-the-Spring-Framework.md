Spring is an Integration Framework for developing Enterprise Applications easily.

Spring is an Open Source framework , developed by Rod Johnson.

Spring's Pledge 

```
J2EE should be Easy to Use
```

Spring framework simplifies complexity of enterprise applications because it uses Java beans to implement enterprise applications that were previously possible only with enterprise beans.

The Spring Framework is a Java platform that provides comprehensive infrastructure support for developing Java applications. Spring handles the infrastructure so application developer can focus on your application.

As a application developer how can i benefit from the Spring platform:

* Make a Java method execute in a database transaction without having to deal with transaction APIs.
* Make a local Java method an HTTP endpoint without having to deal with the Servlet API.
* Make a local Java method a message handler without having to deal with the JMS API.
* Make a local Java method a management operation without having to deal with the JMX API.

## Features of Spring Framework
Spring framework is feature rich framework and it comes with following features:
**1. Lightweight**
Spring is modular lightweight framework which allows you to selectively use any of its module on the top of Spring Core.

**2. Inversion Of Control (IOC)**
This is another top feature of Spring framework where application dependencies are satisfied by the framework itself. Framework creates the object in runtime and satisfies application dependencies.

**3. Aspect Oriented Programming (AOP)**
Aspect Oriented Programming (AOP) is very popular in programming world and in Spring it is well implemented. Developer can use Aspect Oriented Programming (AOP feature of Spring to develop application in which business logic is separated from system services.

**4. Container**
Spring provides their own container for managing the bean lifecycle.

**5. MVC Framework**
Spring MVC Framework is used for developing MVC based web applications.

**6. Transaction Management**
Spring framework provides generic Transaction Management layer which can be used with or without J2EE(JEE) environment.

**7. JDBC Exception Handling**
Spring provides their own abstraction of JDBC exception which further simplify the exception handling in program.

## Benefits of Spring Framework
Here are advantages of Spring Framework:
**1. Solving difficulties of Enterprise application development**
Spring is solving the difficulties of development of complex applications, it provides Spring Core,  Spring IoC and Spring AOP for integrating various components of business applications.

**2. Support Enterprise application development through POJOs**
Spring supports development of Enterprise application development using the POJO classes which removes the need of importing heavy Enterprise container during development. This makes application testing much easier.

**3. Easy integration other frameworks**
Spring designed to be used with all other frameworks of Java, you can use ORM, Struts, Hibernate and other frameworks of Java together. Spring framework do not impose any restriction on the frameworks to be used together.

**4. Application Testing**
Spring Container can be used to develop and run test cases outside enterprise container which makes testing much easier.

**5. Modularity**
Spring framework is modular framework and it comes with many modules such as Spring MVC, Spring ORM, Spring JDBC, Spring Transactions etc. which can used as per application requirement in modular fashion.

**6. Spring Transaction Management**
Spring Transaction Management interface is very flexible it can configured to use local transactions in small application which can be scaled to JTA for global transactions.

Spring is a lightweight framework. It can be thought of as a framework of frameworks because it provides support to various frameworks such as Struts, Hibernate, Tapestry, EJB, JSF etc. Spring provides many modules
## Spring Modules Overview

The Spring Framework consists of features organized into about 20 modules. These modules are grouped into Core Container, Data Access/Integration, Web, AOP (Aspect Oriented Programming), Instrumentation, Messaging, and Test.


### 1. Core Container
The Core Container consists of the 
* spring-core
* spring-beans
* spring-context,spring-context-support
* spring-expression (Spring Expression Language) 
1. The **spring-core** and **spring-beans** modules provide the fundamental parts of the framework, including the IoC and Dependency Injection features.

2. The Context (**spring-context**) module builds on the solid base provided by the Core and Beans modules: it is a means to access objects in a framework-style manner that is similar to a JNDI registry.

3. **spring-context-support** provides support for integrating common third-party libraries into a Spring application context, in particular for caching (EhCache, JCache) and scheduling (CommonJ, Quartz).

4. The **spring-expression** module provides a powerful Expression Language for querying and manipulating an object graph at runtime. It is an extension of the unified expression language (unified EL) as specified in the JSP 2.1 specification.

### 2. Spring AOP Module
Spring AOP separates business logic from system services such as logging, Transaction management, Persistence, Application resources(e.g : connection pooling).
The separate **spring-aspects** module provides integration with AspectJ.

### 3. Messaging
Spring Framework 4 includes a spring-messaging module with key abstractions from the Spring Integration project such as Message, MessageChannel, MessageHandler, and others to serve as a foundation for messaging-based applications. The module also includes a set of annotations for mapping messages to methods, similar to the Spring MVC annotation based programming model.

### 4. Data Access/Integration
The Data Access/Integration layer consists of the JDBC, ORM, OXM, JMS, and Transaction modules.

The **spring-jdbc** module provides a JDBC-abstraction layer that removes the need to do tedious JDBC coding and parsing of database-vendor specific error codes.

The **spring-tx** module supports programmatic and declarative transaction management for classes that implement special interfaces and for all your POJOs (Plain Old Java Objects).

The **spring-orm** module provides integration layers for popular object-relational mapping APIs, including JPA and Hibernate. Using the spring-orm module you can use these O/R-mapping frameworks in combination with all of the other features Spring offers, such as the simple declarative transaction management feature mentioned previously.

The **spring-oxm** module provides an abstraction layer that supports Object/XML mapping implementations such as JAXB, Castor, JiBX and XStream.

The **spring-jms** module (Java Messaging Service) contains features for producing and consuming messages. Since Spring Framework 4.1, it provides integration with the spring-messaging module.

### 5. Web
The Web layer consists of the spring-web, spring-webmvc and spring-websocket modules.

1. The `spring-web` module provides basic web-oriented integration features such as multipart file upload functionality and the initialization of the IoC container using Servlet listeners and a web-oriented application context. It also contains an HTTP client and the web-related parts of Spring’s remoting support.

2. The **spring-webmvc** module (also known as the Web-Servlet module) contains Spring’s model-view-controller (MVC) and REST Web Services implementation for web applications. Spring’s MVC framework provides a clean separation between domain model code and web forms and integrates with all of the other features of the Spring Framework.

### 6. Test
The spring-test module supports the unit testing and integration testing of Spring components with JUnit or TestNG. It provides consistent loading of Spring ApplicationContexts and caching of those contexts. It also provides mock objects that you can use to test your code in isolation.
