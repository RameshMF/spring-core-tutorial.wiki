## Singleton vs Prototype
Here’s an example to show you what’s the different between bean scope : singleton and prototype.
Let's create `UserService` class which is common for singleton and prototype scope examples.
```java
public class UserService {
	
	private String name;

	public String getName() {
		return name;
	}

	public void setName(String name) {
		this.name = name;
	}
}
```
## Singleton scope example
If no bean scope is specified in bean configuration file, default to singleton. Let's create java based configuration file.
```java
import org.springframework.context.annotation.Bean;

import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Scope;

import com.javadevsguide.springframework.di.service.UserService;

@Configuration
public class AppConfiguration {

	@Bean
	// @Scope("singleton")
	public UserService userService(){
		return new UserService();
	}
}
```
Note that `@Scope("singleton")` annotation is commented as Singleton Scope is default.

Let's test this Singleton scope using application context standalone main() method.
```java
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;

import com.javadevsguide.springframework.di.config.AppConfiguration;
import com.javadevsguide.springframework.di.service.UserService;

public class TestApplication {
	public static void main(String[] args) {
		ApplicationContext applicationContext = new AnnotationConfigApplicationContext(AppConfiguration.class);
		UserService  userService = applicationContext.getBean(UserService.class);
		userService.setName("Singleton scope test");
		System.out.println(userService.getName());
		
		UserService  userService1 = applicationContext.getBean(UserService.class);
		System.out.println(userService1.getName());
	}
}
```
Output :
```
Singleton scope test

Singleton scope test
```
Since the bean ‘userService’ is in singleton scope, the second retrieval by ‘userService1’ will display the message set by ‘userService’ also, even it’s retrieve by a new getBean() method. In singleton, only a single instance per Spring IoC container, no matter how many time you retrieve it with getBean(), it will always return the same instance.

## Prototype scope example
Define `@Scope("prototype")` bean scope in bean java based configuration file. Let's create java based configuration file.
```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Scope;

import com.javadevsguide.springframework.di.service.UserService;

@Configuration
public class AppConfiguration {

	@Bean
	@Scope("prototype")
	public UserService userService(){
		return new UserService();
	}
}
```
Let's test this Prototype scope using application context standalone main() method.
```java
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;

import com.javadevsguide.springframework.di.config.AppConfiguration;
import com.javadevsguide.springframework.di.service.UserService;

public class TestApplication {
	public static void main(String[] args) {
		ApplicationContext applicationContext = new AnnotationConfigApplicationContext(AppConfiguration.class);
		UserService  userService = applicationContext.getBean(UserService.class);
		userService.setName("Prototype scope test");
		System.out.println(userService.getName());
		
		UserService  userService1 = applicationContext.getBean(UserService.class);
		System.out.println(userService1.getName());
	}
}
```

Output:
```
Prototype scope test

null
```
In prototype scope, you will have a new instance for each getBean() method called. since the output is null in second retrieval.

## Bean scopes annotations on spring annotation based configuration
You can also use annotation to define your bean scope.
```java
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Service;

@Service
@Scope("prototype")
public class CustomerService 
{
	String message;
	
	public String getMessage() {
		return message;
	}

	public void setMessage(String message) {
		this.message = message;
	}
}
```
Enable auto component scanning

```java
@Configuration
@ComponentScan("com.javadevsguide.springframework.di")
public class AppConfiguration {
}
```