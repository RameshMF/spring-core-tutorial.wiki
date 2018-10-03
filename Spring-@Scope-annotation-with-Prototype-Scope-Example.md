In this article, we will discuss how to create a bean, scoped as a prototype, using the @Scope annotation.

We use @Scope to define the scope of a @Component class or a @Bean definition. It can be either singleton, prototype, request, session, globalSession or some custom scope. In this article, we will discuss a prototype scope with an example.

When a spring bean is scoped as a prototype, the Spring IoC container creates new bean instance every time when a request is made for that bean.

We can define the scope of a bean as prototype using scope="prototype" attribute of <bean/> element or using @Scope(value = ConfigurableBeanFactory.SCOPE_PROTOTYPE) annotation.

we will demonstrate this example using Annotation based (@Component) as well as Java-based configuration(@Bean).
## Spring @Scope Annotation + Prototype Scope + @Component Example
Let's create an example to demonstrates usage of use @Scope annotation with a prototype scope in a spring application.

### Tools and technologies used
* Spring Framework - 5.1.0.RELEASE
* JDK - 8 or later
* Maven - 3.2+
* IDE - Eclipse Mars/STS
### Project Structure
Below diagram shows a project structure for your reference - 

diagram here

Create MessageService interface as follows.
### MessageService.java
```java
package net.javaguides.spring.scope;

public interface MessageService {

    String getMessage();

    void setMessage(String message);
}
```
Let's create TwitterMessageService class which implements MessageService interface.
### TwitterMessageService.java
```java
package net.javaguides.spring.scope;

import org.springframework.beans.factory.config.ConfigurableBeanFactory;
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Component;

@Component
@Scope(value = ConfigurableBeanFactory.SCOPE_PROTOTYPE)
public class TwitterMessageService implements MessageService {

    private String message;

    @Override
    public String getMessage() {
        return message;
    }

    @Override
    public void setMessage(String message) {
        this.message = message;
    }
}
```
### Annotation Based Configuration - AppConfig.java
Declare the above beans in java based configuration class.

```java
package net.javaguides.spring.scope;

import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;

@Configuration
@ComponentScan(basePackages = "net.javaguides.spring")
public class AppConfig {
	
}
```
@ComponentScan annotation scans all beans whose class is annotated by the @Component annotation in a package specified by basePackages attribute.

### Running Spring Application - Application.java
Let's create a main class and run an application.
```java
package net.javaguides.spring.scope;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class Application {
	public static void main(String[] args) {
		AnnotationConfigApplicationContext  context = new AnnotationConfigApplicationContext(AppConfig.class);
		MessageService messageService = context.getBean(MessageService.class);
		messageService.setMessage("TwitterMessageService Implementation");
		System.out.println(messageService.getMessage());
		
		MessageService messageService1 = context.getBean(MessageService.class);
		System.out.println(messageService1.getMessage());
		context.close();
	}
}
```
### Output
```
TwitterMessageService Implementation
null
```

Let's develop same example using Java based configuration with @Bean annotation.
## Spring @Scope Annotation + Prototype Scope + @Bean Example
Create MessageService interface as follows.
### MessageService.java
```java
package net.javaguides.spring.scope;

public interface MessageService {

    String getMessage();

    void setMessage(String message);
}
```
Let's create TwitterMessageService class which implements MessageService interface.
### TwitterMessageService.java
```java
package net.javaguides.spring.scope;

import org.springframework.beans.factory.config.ConfigurableBeanFactory;
import org.springframework.context.annotation.Scope;
import org.springframework.stereotype.Component;

public class TwitterMessageService implements MessageService {

    private String message;

    @Override
    public String getMessage() {
        return message;
    }

    @Override
    public void setMessage(String message) {
        this.message = message;
    }
}
```
### Annotation Based Configuration - AppConfig.java
Declare the above beans in java based configuration class.

```java
package net.javaguides.spring.scope;

import org.springframework.beans.factory.config.ConfigurableBeanFactory;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Scope;

@Configuration
public class AppConfig {

    @Bean
    @Scope(value = ConfigurableBeanFactory.SCOPE_PROTOTYPE)
    public MessageService messageService() {
        return new TwitterMessageService();
    }
}
```
@ComponentScan annotation scans all beans whose class is annotated by the @Component annotation in a package specified by basePackages attribute.

### Running Spring Application - Application.java
Let's create a main class and run an application.
```java
package net.javaguides.spring.scope;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class Application {
	public static void main(String[] args) {
		AnnotationConfigApplicationContext  context = new AnnotationConfigApplicationContext(AppConfig.class);
		MessageService messageService = context.getBean(MessageService.class);
		messageService.setMessage("TwitterMessageService Implementation");
		System.out.println(messageService.getMessage());
		
		MessageService messageService1 = context.getBean(MessageService.class);
		System.out.println(messageService1.getMessage());
		context.close();
	}
}
```
### Output
```
TwitterMessageService Implementation
null
```
