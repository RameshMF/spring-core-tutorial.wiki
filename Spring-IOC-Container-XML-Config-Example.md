In a previous article, we have discussed What is Spring IOC Container and it's working, Now in this article, we will discuss a simple example to demonstrate how Spring IOC Container works?

The Spring IOC container is responsible for instantiating, configuring, and assembling the Spring beans. The container gets its instructions on what objects to instantiate, configure, and assemble by reading configuration metadata. The configuration metadata is represented in XML, Java annotations, or Java code. It lets you express the objects that compose your application and the rich interdependencies between those objects.

Three ways we can supply Configuration Metadata to Spring IoC container

1. XML-based configuration
1. Annotation-based configuration
1. Java-based configuration

In this example, we will supply XML-based configuration metadata to Spring IoC container.

### Spring Development Process
Follow these three steps to develop a spring application:
1. Configure your Spring Beans
2. Create a Spring Container
3. Retrieve Beans from Spring Container

## 1. Configure your Spring Beans
### What Is a Spring Bean?
This is a very simple question that is often overcomplicated. Usually, Spring beans are Java objects that are managed by the Spring container.

Here is a simple Spring bean example:
```java
package net.javaguides.spring.ioc;

public class HelloWorld {
    private String message;

    public void setMessage(String message) {
        this.message = message;
    }

    public void getMessage() {
        System.out.println("My Message : " + message);
    }
}
```
### Configuration Metadata - Configure HelloWorld Spring Beans 
```xml
<?xml version = "1.0" encoding = "UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
	xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://www.springframework.org/schema/beans
   http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">
   
	<bean id="helloWorld" class="net.javaguides.spring.ioc.HelloWorld">
		<property name="message" value="Hello World!" />
	</bean>
</beans>
```
## 2. Create a Spring Container
If we have spring bean configuration XML file in a standalone application, then we can use ClassPathXmlApplicationContext class to load the file and get the container object.
```java
package net.javaguides.spring.ioc;

import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class Application {
    public static void main(String[] args) {
        ApplicationContext context = new ClassPathXmlApplicationContext("applicationContext.xml");
    }
}
```
## 3. Retrieve Beans from Spring Container
ApplicationContext interface provides getBean() method to retrieve bean from spring container.
```java
package net.javaguides.spring.ioc;

import org.springframework.context.ApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public class Application {
    public static void main(String[] args) {
        ApplicationContext context = new ClassPathXmlApplicationContext("applicationContext.xml");
        HelloWorld obj = (HelloWorld) context.getBean("helloWorld");
        obj.getMessage();
    }
}
```
Output:
```
My Message : Hello World!
```