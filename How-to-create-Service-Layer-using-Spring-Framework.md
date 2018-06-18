Roles of Service Layer.

Service plays the following 2 roles.

1. Provides business logic to Controller.

Business logic consists of **create, update, consistency check etc of business data** as well as all the processes related to business logic.
Create and update process of business data should be delegated to Repository(or O/R Mapper) or DAO layer and service should be limited to implementation of business rules.

2. Declare transaction boundary.

Declare transaction boundary when business logic is performing any operation which requires ensuring data consistency (mainly data update process).
Even in case of logic that just read the data, often there are cases where transaction management is required due to the nature of business requirements. In such cases, declare transaction boundary.
Transaction boundary must be set in Service layer as a principle rule. If it is found to be set in application layer (Web layer), there is a possibility that the extraction of business logic has
not been performed correctly.

Structure of Service Classes
There are two kind of service classes . Service and SharedService.
Service and SharedService  consists of Service interfaces classes plays the following role.
A Java class or POJO (Plain Old Java Object) having `@Service` annotation is defined as Service or SharedService class.
it is strongly recommended to implement the method to be re-used in the SharedService class
Service class : Provides business logic to the specific Controller. Service class methods must not implement logic that need to be reused.
SharedService class: Provides shared (reusable) logic for multiple Controllers and Service classes.

**Reason for separating Service and SharedService**

Logic that cannot be (should not be) reused and logic that can be (should be) reused exist in the business logic.
To implement these 2 logics in the same class, it is difficult to decide whether a method can be re-used or not.
To avoid this problem, it is strongly recommended to implement the method to be re-used in the SharedService classin this guideline.

### Creation of Service Class

**Methods of creating service class**
Below are the points to be taken care of while creating Service class.

**Creation of Service interface**
```java
public interface CartService { // (1)
    // omitted
}
```
**It is recommended to create Service interface.**
By providing an interface, it is possible to execute the method published as Service explicitly.

**Creation of Service class**

```java
@Service // (1)
@Transactional // (2)
public class CartServiceImpl implements CartService { // (3) (4)
    // omitted
}
```
```xml
<context:component-scan base-package="xxx.yyy.zzz.domain" /> <!-- (1) -->
```
1. Add @Service annotation to class.
By adding the above annotation, bean definition in configuration file is not required.
Specify package for component scanning in base-package attribute of <context:component-scan> element.
In case of this example, all the classes in “xxx.yyy.zzz.domain” is registered in container.

2. Add @Transactional annotation to class.
By adding the above annotation, transaction boundary is set for to the all the methods of the Service class.
value attribute should be specified as required.
Refer to Information required for “Declarative transaction management” for details.
Moreover, to understand the points to be noted when using @Transactional annotation, it is advisable to confirm with “Settings for using transaction management”.

3. Consider interface name as XxxService and class name as XxxServiceImpl.
Any naming conventions can be used. However, it is recommended to use distinguishable naming conventions for Service class and SharedService class.

4. Service class must not maintain state. Register it in container as bean of singleton scope .
Objects (POJO such as Entity/DTO/VO) and values (primitive type, primitive wrapper class) where state changes in each thread should not be maintained in class level fields.
Setting scope to any value other than singleton (prototype, request, session) using @Scope annotation is also prohibited.

### Creation of methods of Service class

Below are the points to be taken care of while writing methods of Service class.

**Creation of method of Service interface**

```java
public interface CartService {
    Cart createCart(); // (1) (2)
    Cart findCart(String cartId); // (1) (2)
}
```
**Creation of methods of Service class**
```java
@Service
@Transactional
public class CartServiceImpl implements CartService {

    @Inject
    CartRepository cartRepository;

    public Cart createCart() { // (1) (2)
        Cart cart = new Cart();
        // ...
        cartRepository.save(cart);
        return cart;
    }

    @Transactional(readOnly = true) // (3)
    public Cart findCart(String cartId) { // (1) (2)
        Cart cart = cartRepository.findByCartId(cartId);
        // ...
        return cart;
    }

}
```
```
Transaction definition of business logic for reference

When business logic for reference is to be implemented, by specifying @Transactional(readOnly = true), instruction can be given to run the SQL under “Read-only transactions” for JDBC driver.

The way of handling read-only transactions depends on the implementation of JDBC driver; hence, confirm the specifications of JDBC driver to be used.
```

### Regarding arguments and return values of methods of Service class

The below points must be considered for arguments and return values of methods of Service class.

Serializable classes (class implementing `java.io.Serializable`) must be used for arguments and return values of Service class.
Since there is possibility of Service class getting deployed as distributed application, it is recommended to allow only Serializable class.
Typical arguments and return values of the methods are as follows.

* Primitive types (int, long)
* Primitive wrapper classes (java.lang.Integer, java.lang.Long)
* java standard classes (java.lang.String, java.util.Date)
* Domain objects (Entity, DTO)
* Input/output objects (DTO)
* Collection (implementation class of java.util.Collection) of above types
* void
* etc …

* Objects (javax.servlet.http.HttpServletRequest , javax.servlet.http.HttpServletResponse , javax.servlet.http.HttpSession , org.springframework.http.server.ServletServerHttpRequest) which are dependent on implementation architecture of application layer (Servlet API or web layer API of Spring).
* Model(Form, DTO) classes of application layer
* Implementation classes of java.util.Map

## Implementation of logic
Implementation in Service and SharedService is explained here.

Service and SharedService has implementation of logic related to operations such as data fetch, update, consistency check of business data and implementation related to business rules.

Example of a typical logic is explained below.


**Operate on business data**

Refer to the following for the examples of data (Entity) fetch and update.

* When using MyBatis3, Database Access (MyBatis3)
* When using JPA, Database Access (JPA)

**Returning messages**

Warning message and business error message are the two type of messages which must be resolved in Service (refer to the figure in red broken line below).
Other messages should be resolved in application layer.
Refer to Message Management for message types and message pattern.

**Returning warning message**
Message object must be returned for warning message. If domain object such as Entity needs to be returned with it,
message object and domain object should inserted into output object (DTO) and this output object must be returned.
Message object ( org.terasoluna.gfw.common.message.ResultMessages ) is provided as common library. When the class provided in common library
does not fulfill the requirements, message object should be created for each project.
Creation of DTO
```java
public class OrderResult implements Serializable {
    private ResultMessages warnMessages;
    private Order order;

    // omitted

}
```
## Implementation of method of Service class

Following is an example of implementation of displaying a warning message. The message is “Products may not be delivered together since the order includes products which are not available right now”.
```java
public OrderResult submitOrder(Order order) {

    // omitted

    boolean hasOrderProduct = orderRepository.existsByOrderProduct(order); // (1)

    // omitted

    Order order = orderRepository.save(order);

    // omitted

    ResultMessages warnMessages = null;
    // (2)
    if(hasOrderProduct) {
        warnMessages = ResultMessages.warn().add("w.xx.xx.0001");
    }
    // (3)
    OrderResult orderResult = new OrderResult();
    orderResult.setOrder(order);
    orderResult.setWarnMessages(warnMessages);
    return orderResult;
}
```
Notifying business error
Business exception is thrown when business rules are violated while executing business logic.
The following can be the cases.
* When reservation date exceeds deadline while making tour reservation
* When the product is out of stock at the time of placing an order
etc …
Business exception ( org.terasoluna.gfw.common.exception.BusinessException ) is provided as common library.
When business exception class provided in common library does not fulfill the requirements, business exception class should be created in the project.
It is recommended to create business exception class as subclass of `java.lang.RuntimeException`.

Notifying System Error

System exception is thrown when error occurs in system while executing business logic.
The following can be the cases.
When master data, directories and files that should already exist, do not exist
When a checked exception generated by a library method is caught and this exception indicates abnormal system state.
etc …
System exception (org.terasoluna.gfw.common.exception.SystemException) is provided as common library.
When system exception class provided in common library does not fulfill the requirements, system exception class should be created in the project.
It is recommended to create system exception class as subclass of java.lang.RuntimeException.
The reason is system exception should not be handled by application code and rollback target of @Transactinal annotation is set to java.lang.RuntimeException by default.
Example of throwing system exception.
Example notifying the non-existence of the specific product in product master as system error is shown below.
```java
ItemMaster itemMaster = itemMasterRepository.findOne(itemCode);
if(itemMaster == null) { // (1)
    throw new SystemException("e.xx.fw.0001",
        "Item master data is not found. item code is " + itemCode + ".");
}
```