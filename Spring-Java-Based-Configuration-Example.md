In this example , we use some of annotations like `@Configuration`, `@Bean`, `@Import` and `@ComponentScan` to demonstrate java based configuration.

Let's create `AppConfiguration` and `AppConfiguration2`java classes and annotated with `@Configuration` annotation.
`@ComponentScan`:  annotation is used to auto scan the components which are annotated with @Controller, @Service, @Repository and @Component but this is annotation based component scanning.

`@Import` : Much as the <import/> element is used within Spring XML files to aid in modularizing configurations, the @Import annotation allows for loading @Bean definitions from another configuration class.

```java
@Configuration
public class AppConfiguration2 {
	
	@Bean(name="twitterService")
	public MessageService twitterService(){
		return new TwitterService();
	}
		
	@Bean
	public MessageProcessor messageProcessor(){
		return new MessageProcessorImpl(twitterService());
	}
}
```

Let's create main app configuration class
```java
@Configuration
@ComponentScan("com.javadevsguide.springframework.di")
@Import(AppConfiguration2.class)
public class AppConfiguration {

	@Bean(name="emailService")
	public MessageService emailService(){
		return new EmailService();
	}
	
	@Bean(name="smsService")
	public MessageService smsService(){
		return new SMSService();
	}
	
}
```

Create `MessageService` interface and it's multiple implementations.
```java
public interface MessageService {
	public void sendMsg(String message);
}
```

```java
public class SMSService implements MessageService{

	public void sendMsg(String message) {
		System.out.println(message);
	}

}
```
```java
public class EmailService implements MessageService{

	public void sendMsg(String message) {
		System.out.println(message);
	}

}
```
```java
public class TwitterService implements MessageService{

	public void sendMsg(String message) {
		System.out.println(message);
	}

}
```
```java
public interface MessageProcessor {
	public void processMsg(String message);
}
```
```java
public class MessageProcessorImpl implements MessageProcessor {

	private MessageService messageService;

	@Autowired
	public MessageProcessorImpl(@Qualifier("TwitterService") MessageService messageService) {
		this.messageService = messageService;
	}

	public void processMsg(String message) {
		messageService.sendMsg(message);
	}
}
```
Let's test this application
```java
public class TestApplication {
	public static void main(String[] args) {
		ApplicationContext applicationContext = new AnnotationConfigApplicationContext(AppConfiguration.class);
		MessageProcessor  userService = applicationContext.getBean(MessageProcessor.class);
		userService.processMsg("twitter message sending ");
	}
}
```
Output:

```
twitter message sending 
```


