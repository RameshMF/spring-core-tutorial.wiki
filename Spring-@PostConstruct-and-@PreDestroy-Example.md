In Spring, to interact with the container’s management of the bean lifecycle, you can implement the Spring InitializingBean and DisposableBean interfaces. The container calls afterPropertiesSet() for the former and destroy() for the latter to let the bean perform certain actions upon initialization and destruction of your beans. In this article, we will discuss how to use method-level annotations @PostConstruct and @PreDestroy to customize the nature of a Bean.

> Note that the @PostConstruct and @PreDestroy annotation does not belong to Spring, it’s located in the J2ee library – common-annotations.jar.

> The JSR-250 @PostConstruct and @PreDestroy annotations are generally considered best practice for receiving lifecycle callbacks in a modern Spring application. Using these annotations means that your beans are not coupled to Spring-specific interfaces.

The Spring internally uses CommonAnnotationBeanPostProcessor Class to handle JSR-250 lifecycle @PostConstruct and @PreDestroy annotations.

The @PostConstruct annotation is used on a method that needs to be executed after dependency injection is done to perform any initialization.

The @PreDestroy annotation is used on methods as a callback notification to signal that the instance is in the process of being removed by the container.

In this article, for quickly demonstrating we use Spring 5.1.0.RELEASE latest release.

## Spring @PostConstruct and @PreDestroy Example
In real time projects, we populate a database table with some records during application startup and will be delete records from same database table during application shutdown.

In this example, we will populate List data structure with few user objects during application startup using init() method annotated with @PostConstruct annotation. We will also delete user objects from List during application shutdown using destroy() method annotated with @PreDestroy annotation.

Tools and technologies used
Spring Framework - 5.1.0.RELEASE
JDK - 8 or later
Maven - 3.2+
IDE - Eclipse Mars/STS
Project Structure
Below diagram shows a project structure for your reference -

diagram here

The pom.xml File
Consider the DatabaseInitiaizer bean, whose init() and destroy() methods are annotated with @PostConstruct and @PreDestroy annotations respectively.

### DatabaseInitiaizer.java
```java
package net.guides.springboot.springbeanlifecycleannotation;

import javax.annotation.PostConstruct;
import javax.annotation.PreDestroy;

import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Component;

import net.guides.springboot.springbeanlifecycleannotation.model.User;
import net.guides.springboot.springbeanlifecycleannotation.repository.UserRepository;

@Component
public class DatabaseInitiaizer {

    @Autowired
    private UserRepository userRepository;

    @PostConstruct
    public void init() {
        User user = new User("User");
        User user1 = new User("Admin");
        User user2 = new User("SuperAdmin");
        user = userRepository.save(user);
        System.out.println(user.toString());
        user1 = userRepository.save(user1);
        System.out.println(user1.toString());
        user2 = userRepository.save(user2);
        System.out.println(user2.toString());
    }

    @PreDestroy
    public void destroy() {
        User user = new User("User");
        User user1 = new User("Admin");
        User user2 = new User("SuperAdmin");
        userRepository.delete(user);
        userRepository.delete(user1);
        userRepository.delete(user2);
    }
}
```
### Create JPA Entity - User.java
```java
package net.guides.springboot.springbeanlifecycleannotation.model;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.Table;

@Entity
@Table(name = "user")
public class User {
    @Id
    @GeneratedValue(strategy = GenerationType.AUTO)
    private Integer id;
    private String name;

    public User() {}

    public User(String name) {
        this.name = name;
    }

    public Integer getId() {
        return id;
    }

    public void setId(Integer id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    @Override
    public String toString() {
        return "User [id=" + id + ", name=" + name + "]";
    }
}
```
### Spring Data JPA Repository - UserRepository.java
```java
package net.guides.springboot.springbeanlifecycleannotation.repository;

import org.springframework.data.jpa.repository.JpaRepository;
import org.springframework.stereotype.Repository;

import net.guides.springboot.springbeanlifecycleannotation.model.User;

@Repository
public interface UserRepository extends JpaRepository<User, Integer> {

}
```
## Running Application - SpringBeanLifecycleAnnotationApplication.java
```java
package net.guides.springboot.springbeanlifecycleannotation;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class SpringBeanLifecycleAnnotationApplication {

    public static void main(String[] args) {
        SpringApplication.run(SpringBeanLifecycleAnnotationApplication.class, args);
    }
}
```
From your IDE, run the SpringbootHelloworldApplication.main() method as a standalone Java class.
### Output 
