In this quick article, we’ll discuss Spring’s @Lazy annotation with an example.

By default, the Spring IoC container creates and initializes all singleton beans at time of application startup. We can prevent this pre-initialization of a singleton bean by using the @Lazy annotation.

The @Lazy annotation may be used on any class directly or indirectly annotated with @Component or on methods annotated with @Bean. In this example, we will use a Java-based configuration(using @Configuration and @Bean).

## Spring @Primary Annotation Example
Let's create an example to demonstrates usage of use @Lazy annotation in a spring application.

### Tools and technologies used
* Spring Framework - 5.1.0.RELEASE
* JDK - 8 or later
* Maven - 3.2+
* IDE - Eclipse Mars/STS
### Project Structure
Below diagram shows a project structure for your reference - 

diagram here

### Create Spring Beans - FirstBean and SecondBean
FirstBean.java
```java
package net.javaguides.spring.lazy;

public class FirstBean {

    public FirstBean() {
        System.out.println("Inside FirstBean Constuctor");
    }

    public void test() {
        System.out.println("Method of FirstBean Class");
    }
}
```
SecondBean.java
```java
package net.javaguides.spring.lazy;

public class SecondBean {

    public SecondBean() {
        System.out.println("Inside SecondBean Constuctor");
    }

    public void test() {
        System.out.println("Method of SecondBean Class");
    }
}
```
### Java Based Configuration - AppConfig.java
Declare the above beans in java based configuration class.

```java
package net.javaguides.spring.lazy;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.context.annotation.Lazy;

@Configuration
public class AppConfig {

    @Lazy(value = true)
    @Bean
    public FirstBean firstBean() {
        return new FirstBean();
    }

    @Bean
    public SecondBean secondBean() {
        return new SecondBean();
    }
}
```
### Running Spring Application - Application.java
Let's create main class and run application.
```java
package net.javaguides.spring.lazy;

import org.springframework.context.annotation.AnnotationConfigApplicationContext;

public class Application {
    public static void main(String[] args) {
        AnnotationConfigApplicationContext context = new AnnotationConfigApplicationContext(AppConfig.class);
        FirstBean firstBean = context.getBean(FirstBean.class);
        firstBean.test();
        context.close();
    }
}
```
### Output
```
Inside SecondBean Constuctor
Inside FirstBean Constuctor
Method of FirstBean Class
```
As we can see, bean secondBean is initialized by Spring container while bean firstBean is initialized explicitly.