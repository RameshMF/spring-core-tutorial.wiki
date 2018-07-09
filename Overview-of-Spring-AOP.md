## 1. Overview of AOP
### 1.1. What is aspect-oriented programming?
AOP is an acronym for _A_spect _O_riented _P_rogramming, a term that refers to a type of programming that aims to increase modularity by allowing the separation of cross-cutting concerns. A cross-cutting concern is a functionality that is tangled with business code, which usually cannot be separated from the business logic. 

Auditing, security, Logging and transaction management are good examples of cross cutting concerns. 

They are mingled with the business code, heavily coupled with the functionality that might be affected if they fail. These are good candidates for separation using aspects, because there is no design pattern that would allow writing the code in such a way that they would be separated from the business logic. This means that additional behavior is added to existing behavior when the application is compiled. So transaction management, security logic, and auditing can be developed separately and mingled with the functionality at compile time. This is done by defining an advice containing code that will be executed in a location named join point specified by a pointcut. This approach allows for code implementing behavior that is not related to business logic to be separated from functional code, the result being a more modular, less coupled, and less cluttered application.

The business or base code is not actually changed; you can imagine aspects as plugins. They modify the behavior, not the actual implementation.

### 1.2 What is cross-cutting concerns?

In software development, functions that span multiple points of an application are called cross-cutting concerns.
Typically, these cross-cutting concerns are conceptually separate from (but often embedded directly within) the application’s business logic. Separating these cross-cutting concerns from the business logic is where aspect oriented
programming (AOP) goes to work. Auditing, security, Logging and transaction management are good examples of cross cutting concerns.

Aspect-Oriented Programming (AOP) complements Object-Oriented Programming (OOP) by providing another way of thinking about program structure. The key unit of modularity in OOP is the _class_, whereas in AOP the unit of modularity is the _aspect_. Aspects enable the modularization of concerns such as transaction management that cut across multiple types and objects.

### 1.3 Examples of cross-cutting concerns
Cross-cutting concerns:
* Auditing
* Security
* Logging
* Transaction management
* Caching
* Internationalization
* Error detection and correction
* Memory management
* Performance monitoring
* Synchronization

## 2. AOP Concepts and Terminology

### 2.1 Aspect

A modularization of a concern that cuts across multiple classes. Transaction management is a good example of a crosscutting concern in enterprise Java applications. In Spring AOP, aspects are implemented using regular classes (the schema-based approach) or regular classes annotated with the @Aspect annotation.

### 2.2 Join point
A point during the execution of a program, such as the execution of a method or the handling of an exception. In Spring AOP, a join point always represents a method execution.

### 2.3 Advice
Action taken by an aspect at a particular join point. In Spring AOP there are multiple advice types:

**Before advice** : Methods annotated with _@Before_ that will execute before the join point. These methods do not prevent the execution of the target method unless they throw an exception.

**After returning advice** : Methods annotated with _@AfterReturning_ that will execute after a join point completes normally, meaning that the target method returns normally without throwing an exception.

**After throwing advice** : Methods annotated with _@AfterThrowing_ that will execute after a join point execution ends by throwing an exception.

**After (finally) advice** : Methods annotated with _@After_ that will execute after a join point execution, no matter how the execution ended.

**Around advice** : Methods annotated with _@Around_ intercept the target method and surround the join point. This is the most powerful type of advice, since it can perform custom behavior before and after the invocation.

### 2.3 Pointcut
A predicate that matches join points. Advice is associated with a pointcut expression and runs at any join point matched by the pointcut (for example, the execution of a method with a certain name). The concept of join points as matched by pointcut expressions is central to AOP, and Spring uses the AspectJ pointcut expression language by default.

### 2.4 Introduction
Declaring additional methods or fields on behalf of a type. Spring AOP allows you to introduce new interfaces (and a corresponding implementation) to any advised object. For example, you could use an introduction to make a bean implement an IsModified interface, to simplify caching. (An introduction is known as an inter-type declaration in the AspectJ community.)

### 2.5 Target object
Object being advised by one or more aspects. Also referred to as the advised object. Since Spring AOP is implemented using runtime proxies, this object will always be a proxied object.

### 2.6 AOP proxy
An object created by the AOP framework in order to implement the aspect contracts (advise method executions and so on). In the Spring Framework, an AOP proxy will be a JDK dynamic proxy or a CGLIB proxy.

### 2.7 Weaving
Linking aspects with other application types or objects to create an advised object. This can be done at compile time (using the AspectJ compiler, for example), load time, or at runtime. Spring AOP, like other pure Java AOP frameworks, performs weaving at runtime.

## 3. AOP Implementations
AOP implementations are provided by:

* AspectJ
* Spring AOP
* JBoss AOP

In this blog, we will only focus on Spring’s AOP support.
## 4. Spring’s AOP support
Spring’s support for AOP comes in four styles:
* Classic Spring proxy-based AOP
* Pure-POJO aspects
* @AspectJ annotation-driven aspects
* Injected AspectJ aspects (available in all versions of Spring)
The first three styles are all variations on Spring’s own AOP implementation. Spring AOP is built around dynamic proxies. Consequently, Spring’s AOP support is limited to method interception.