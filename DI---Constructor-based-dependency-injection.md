Dependency injection (DI) is a process whereby objects define their dependencies, that is, the other objects they work with, only through constructor arguments, arguments to a factory method, or properties that are set on the object instance after it is constructed or returned from a factory method. The container then injects those dependencies when it creates the bean. This process is fundamentally the inverse, hence the name Inversion of Control (IoC), of the bean itself controlling the instantiation or location of its dependencies on its own by using direct construction of classes, or the Service Locator pattern.

## Advantages of Dependency Injection
* **Decoupling** : Code is cleaner with the DI principle and decoupling is more effective when objects are provided with their dependencies.

* **Easier to test** : As such, your classes become easier to test, in particular when the dependencies are on interfaces or abstract base classes, which allow for stub or mock implementations to be used in unit tests.

DI exists in two major variants
* Constructor-based dependency injection 
* Setter-based dependency injection.

## Constructor-based dependency injection
Constructor-based DI is accomplished by the container invoking a constructor with a number of arguments, each representing a dependency.

Complete example to demonstrate Constructor-based dependency injection

As we know , spring java and annotation based configurations are quite easy to use in spring based applications so i prefer to use mix of java and annotation based spring configurations.

Step 1: Lets create spring configuration file using java class `AppConfiguration` and annotated with `@Configuration` annotation. This is equivalent to spring xml configuration file without beans definition.
```java
package com.javadevsguide.springframework.di.config;

import org.springframework.context.annotation.ComponentScan;

import org.springframework.context.annotation.Configuration;

@Configuration
@ComponentScan("com.javadevsguide.springframework.di")
public class AppConfiguration {

}
```
2. Now create `MessageService` interface and provide more than two implementation for it.
```java
public interface MessageService {
	public void sendMsg(String message);
}
```
3. Let's implement `MessageService` interface. There are many ways to send message like through email, sms, twitter etc.
```java
@Service("EmailService")
public class EmailService implements MessageService{

	public void sendMsg(String message) {
		System.out.println(message);
	}

}
```
```java
@Service("SMSService")
public class SMSService implements MessageService{

	public void sendMsg(String message) {
		System.out.println(message);
	}

}
```
```java
@Service("TwitterService")
public class TwitterService implements MessageService{

	public void sendMsg(String message) {
		System.out.println(message);
	}

}
```
Note that there are multiple implementation for `MessageService` interface so to avoid ambiguity, lets use `@Qualifier` annotation.

4. It's time to demonstrate usage of Constructor-based dependency injection.
To avoid decoupling always use interfaces or abstract base classes as instance variable and constructor arguments.
In this example we have used `MessageService` interface.

```java
import org.springframework.beans.factory.annotation.Autowired;

import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Component;

import com.javadevsguide.springframework.di.service.MessageService;

@Component
public class ConstructorBasedInjection {

	private MessageService messageService;
	
	@Autowired 
	public ConstructorBasedInjection(@Qualifier("TwitterService")
	MessageService messageService) {
		super();
		this.messageService = messageService;
	}

	public void processMsg(String message) {
		messageService.sendMsg(message);
	}
}
```
5. It's time to test the usage of Constructor-based dependency injection. Lets create IOC container object that is ApplicationContext object and get the beans from it.
```java
import org.springframework.context.ApplicationContext;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;

import com.javadevsguide.springframework.di.config.AppConfiguration;
import com.javadevsguide.springframework.di.field.FieldBasedInjection;

public class TestApplication {
	public static void main(String[] args) {
		ApplicationContext applicationContext = new AnnotationConfigApplicationContext(AppConfiguration.class);
		FieldBasedInjection  fieldBasedInjection = applicationContext.getBean(FieldBasedInjection.class);
		fieldBasedInjection.processMsg("twitter message sending ");
	}
}
```
Output :
```
twitter message sending 
```
Note that we have used `AppConfiguration` class annotated with `@Configuration` for configurations.

