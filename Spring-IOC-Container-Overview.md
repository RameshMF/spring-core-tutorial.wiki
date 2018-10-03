In this article, we will discuss important concept of Spring Framework that is Spring IOC container.

## Spring IOC Container Overview
Spring IoC is the mechanism to achieve loose-coupling between Objects dependencies. To achieve loose coupling and dynamic binding of the objects at runtime, objects dependencies are injected by other assembler objects. Spring IoC container is the program that injects dependencies into an object and makes it ready for our use.

The org.springframework.beans and org.springframework.context packages are the basis for Spring Framework’s IoC container.
Spring framework provides two distinct types of containers.

1. BeanFactory container
2. ApplicationContext container

BeanFactory is the root interface of Spring IoC container. ApplicationContext is the child interface of BeanFactory interface that provides Spring AOP features, i18n etc.

The org.springframework.context.ApplicationContext interface represents the Spring IoC container and is responsible for instantiating, configuring, and assembling the beans. The container gets its instructions on what objects to instantiate, configure, and assemble by reading configuration metadata. The configuration metadata is represented in XML, Java annotations, or Java code. It lets you express the objects that compose your application and the rich interdependencies between those objects.

The following diagram shows a high-level view of how Spring works. Your application classes are combined with configuration metadata so that, after the ApplicationContext is created and initialized, you have a fully configured and executable system or application.

diagram here

### Configuration Metadata
From the above diagram, the Spring IoC container consumes a form of configuration metadata. This configuration metadata represents how you, as an application developer, tell the Spring container to instantiate, configure, and assemble the objects in your application.

Three ways we can supply Configuration Metadata to Spring IoC container

1. XML-based configuration
2. Annotation-based configuration
3. Java-based configuration

## How to Use the Container?
As we know that ApplicationContext is the interface for an advanced factory capable of maintaining a registry of different beans and their dependencies. Now, how to get beans that are configured and stored in ApplicationContext.

ApplicationContext interface provides T getBean(String name, Class<T> requiredType) method to retrieve instances of registered beans.

Spring Framework provides a number of useful ApplicationContext implementation classes that we can use to get the spring context and then the Spring Bean.

Some of the useful ApplicationContext implementations that we use are;

1. AnnotationConfigApplicationContext: If we are using Spring in standalone java applications and using annotations for Configuration, then we can use this to initialize the container and get the bean objects.
1. ClassPathXmlApplicationContext: If we have spring bean configuration xml file in standalone application, then we can use this class to load the file and get the container object.
1. FileSystemXmlApplicationContext: This is similar to ClassPathXmlApplicationContext except that the xml configuration file can be loaded from anywhere in the file system.
1. AnnotationConfigWebApplicationContext and XmlWebApplicationContext for web applications.

### Create and configure beans
```java
ClassPathXmlApplicationContext context = new ClassPathXmlApplicationContext("applicationContext.xml");
```
### Retrieve bean from spring container
```java
Coach theCoach = context.getBean("myCoach", Coach.class);
```
### Using ClassPathXmlApplicationContext Example

The ApplicationContext lets you read bean definitions and access them, as the following example shows:
```java
// create and configure beans
ApplicationContext context = new ClassPathXmlApplicationContext("services.xml", "daos.xml");

// retrieve configured instance
PetStoreService service = context.getBean("petStore", PetStoreService.class);

// use configured instance
List<String> userList = service.getUsernameList();
```

### Using AnnotationConfigApplicationContext Example
```java
public class Application {
	public static void main(String[] args) {
		AnnotationConfigApplicationContext  context = new AnnotationConfigApplicationContext(AppConfig.class);
		MessageService messageService = context.getBean(MessageService.class);
		messageService.setMessage("TwitterMessageService Implementation");
		System.out.println(messageService.getMessage());
		context.close();
	}
}
```

