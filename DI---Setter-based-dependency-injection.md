## Setter-based dependency injection
Setter-based DI is accomplished by the container calling setter methods on your beans after invoking a no-argument constructor or no-argument static factory method to instantiate your bean.

The following example shows a class that can only be dependency-injected using pure setter injection. This class is conventional Java.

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

4. It's time to demonstrate usage of Setter-based dependency injection.
To avoid decoupling always use interfaces or abstract base classes as instance variable and setter method arguments.
In this example we have used `MessageService` interface.

```java
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.stereotype.Component;

import com.javadevsguide.springframework.di.service.MessageService;

@Component
public class SetterBasedInjection {
	private MessageService messageService;

	@Autowired
	@Qualifier("TwitterService")
	public void setMessageService(MessageService messageService) {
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
Note that we have used `AppConfiguration` class annotated with `@Configuration` for configurations.