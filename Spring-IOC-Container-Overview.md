In this article, we will discuss important concept of Spring Framework that is Spring IOC container.

## Spring IOC Container Overview
The org.springframework.beans and org.springframework.context packages are the basis for Spring Framework’s IoC container.
Spring framework provides two distinct types of containers.

1. BeanFactory container
2. ApplicationContext container

The org.springframework.context.ApplicationContext interface represents the Spring IoC container and is responsible for instantiating, configuring, and assembling the beans. The container gets its instructions on what objects to instantiate, configure, and assemble by reading configuration metadata. The configuration metadata is represented in XML, Java annotations, or Java code. It lets you express the objects that compose your application and the rich interdependencies between those objects.

The following diagram shows a high-level view of how Spring works. Your application classes are combined with configuration metadata so that, after the ApplicationContext is created and initialized, you have a fully configured and executable system or application.

diagram here

### Configuration Metadata
From the above diagram, the Spring IoC container consumes a form of configuration metadata. This configuration metadata represents how you, as an application developer, tell the Spring container to instantiate, configure, and assemble the objects in your application.

Three ways we can suppy Configuration Metadata to Spring IoC container

1. XML-based configuration
2. Annotation-based configuration
3. Java-based configuration

