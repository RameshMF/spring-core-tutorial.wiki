## 1. Bean naming for Java Based Configuration
Bean naming is simpler when using java configuration for a number of reasons.

When the name is not defined for a bean declared with Bean, the Spring IoC names the bean with the
annotated method name.

The name can be set by populating the name attribute. The same attribute can receive as argument an array of
names. The first one becomes the name; the rest become aliases.
1. When the name is not defined for a bean declared with Bean the Spring IoC names the bean with the
annotated method name.
Example:
```java
// bean name = dataSource
@Bean
public DataSource dataSource() throws SQLException {
...
}
```

2. We can declare name to bean using name attribute.`
```java
//bean name = one
@Bean(name="one")
public DataSource dataSource() throws SQLException {
...
}
```
3. The name can be set by populating the name attribute. The same attribute can receive as argument an array of
names. The first one becomes the name; the rest become aliases.
```java
//bean name = one, alias = two
@Bean(name={"one", "two"})
public DataSource dataSource() throws SQLException {
...
}
```
## 2. Bean naming for Annotation Based Configuration
When the name is not defined for a bean declared with Component, the Spring IoC creates the name of the
bean from the name of the bean type, by lowercasing the first letter.

For example, let's say _UserRepository_ is spring data jpa repository component the default bean name is _userRepository_
 If you want to rename it, all you have to do is give the name to the @Repository annotation
(or any of the stereotype annotations) as argument:
1. Default bean name
```java
// bean name = jdbcRequestRepo
@Repository
public class JdbcRequestRepo extends
JdbcAbstractRepo<Request> implements RequestRepo{
...
}
```
2. Declare bean name
```java
// bean name = requestRepo
@Repository("requestRepo")
public class JdbcRequestRepo extends
JdbcAbstractRepo<Request> implements RequestRepo{
...
}
// or
@Repository(value="requestRepo")
public class JdbcRequestRepo extends
JdbcAbstractRepo<Request> implements RequestRepo{
...
}
// or
// bean name = requestRepo
@Component("requestRepo")
public class JdbcRequestRepo extends
JdbcAbstractRepo<Request> implements RequestRepo{
...
}
```
The @Description annotation, which was added in Spring 4.x. This annotation is used to add a description to a bean, which is quite useful when beans are exposed for monitoring purposes, as you will see in the JMX section. This can be used together with @Bean and @Component (and its specializations).
```java
@Repository
@Description("This is not the bean you are looking for")
public class JdbcRequestRepo extends JdbcAbstractRepo<Request>
implements RequestRepo {
...
}
```
## 3. Bean naming for XML Based Configuration
1. Default bean name if don't declare
Example:
```xml
<?xml version = "1.0" encoding = "UTF-8"?>

<beans xmlns = "http://www.springframework.org/schema/beans"
   xmlns:xsi = "http://www.w3.org/2001/XMLSchema-instance"
   xsi:schemaLocation = "http://www.springframework.org/schema/beans
   http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">

   <!-- A simple bean definition -->
   <bean class = "com.companyname.projectname.user.UserServiceImpl">
      <!-- collaborators and configuration for this bean go here -->
   </bean>
</beans>
```
The default bean name is camelLower case : userServiceImpl

2. Declare bean name
```xml
<?xml version = "1.0" encoding = "UTF-8"?>

<beans xmlns = "http://www.springframework.org/schema/beans"
   xmlns:xsi = "http://www.w3.org/2001/XMLSchema-instance"
   xsi:schemaLocation = "http://www.springframework.org/schema/beans
   http://www.springframework.org/schema/beans/spring-beans-3.0.xsd">

   <!-- A simple bean definition -->
   <bean id="userServiceImpl" class = "com.companyname.projectname.user.UserServiceImpl">
      <!-- collaborators and configuration for this bean go here -->
   </bean>
</beans>
```