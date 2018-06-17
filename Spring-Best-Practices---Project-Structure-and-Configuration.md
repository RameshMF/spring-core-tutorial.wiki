## Project Packaging Structure
In a typical Spring MVC web application, the web application packaging structure may look:

**Production**
* src/main/java – Java Source code packages and classes
* src/main/resources – NON-Java Resources, such as property files and Spring configuration
* src/main/webapp - deployment descriptor(web.xml), WEB-INF, JSP views under WEB-INF folder, static resources.

**Test**

* src/test/java – Test Source code packages and classes
* src/test/resources – NON-Java Resources, such as property files and Spring configuration

```
── pom.xml
└── src
    ├── main
    │   ├── java
    │   │   └── com
    │   │       └── companyname
    │   │           └── projectname
    │   │               ├── domain
    │   │               │   └── MyDomain.java
    │   │               ├── repository
    │   │               │   └── MyDomainRepository.java
    │   │               ├── service
    │   │               │   ├── MyDomainService.java
    │   │               │   └── internal
    │   │               │       └── MyDomainServiceImpl.java
    │   │               └── web
    │   │                   └── MyDomainController.java
    │   ├── resources
    │   │   ├── META-INF
    │   │   │   └── spring
    │   │   │       ├── applicationContext.xml
    │   │   │       └── database.properties
    │   │   ├── logback-access.xml
    │   │   └── logback.xml
    │   └── webapp
    │       ├── WEB-INF
    │       │   ├── classes
    │       │   ├── i18n
    │       │   ├── layouts
    │       │   ├── spring
    │       │   │   └── webmvc-config.xml
    │       │   ├── views
    │       │   │   ├── myDomain
    │       │   │   │   ├── create.jsp
    │       │   │   │   ├── list.jsp
    │       │   │   │   ├── show.jsp
    │       │   │   │   └── update.jsp
    │       │   │   ├── dataAccessFailure.jsp
    │       │   │   ├── index.jsp
    │       │   │   ├── resourceNotFound.jsp
    │       │   │   ├── uncaughtException.jsp
    │       │   │   └── views.xml
    │       │   └── web.xml
    │       ├── images
    │       └── styles
    ├── site
    │   ├── apt
    │   ├── fml
    │   ├── site.xml
    │   └── xdoc
    └── test
        ├── java
        │   └── com
        │       └── companyname
        │           └── projectname
        │               └── service
        │                   └── MyDomainServiceTests.java
        └── resources
            ├── com
            │   └── companyname
            │       └── projectname
            │           └── service
            │               └── MyDomainServiceTests-context.xml
            └── logback-test.xml
```
### Spring Dependencies Management

**1.Keep all versions in properties section, this will make it easier to upgrade and test newer versions.**
```xml
<properties>
    <spring.data.jpa.version>1.2.0.M1</spring.data.jpa.version>
    <spring.security.version>3.1.1.RELEASE</spring.security.version>
    <spring.version>4.3.7.RELEASE</spring.version>
</properties>
```
**2.Dependency Management section controls transitive dependencies**

USE Maven’s <DependencyManagement> section to control implicit and explicit versions! Transitive dependencies will be resolved by those included in this section.

```xml
<dependencyManagement>
<dependencies>
     <dependency>
        <groupId>org.springframework.data</groupId>
        <artifactId>spring-data-jpa</artifactId>
        <version>${spring.data.jpa.version}</version>
      </dependency>
      <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-beans</artifactId>
        <version>${spring.version}</version>
      </dependency>
      <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context</artifactId>
        <version>${spring.version}</version>
      </dependency>
      <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-web</artifactId>
        <version>${spring.version}</version>
      </dependency>
      <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-webmvc</artifactId>
        <version>${spring.version}</version>
      </dependency>
      <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-core</artifactId>
        <version>${spring.version}</version>
        <exclusions>
          <exclusion>
            <groupId>commons-logging</groupId>
            <artifactId>commons-logging</artifactId>
          </exclusion>
        </exclusions>
      </dependency>
      <dependency>
</dependencies>
</dependencyManagement>
```
**3.All plugins defined with versions in Plugin Management section**

```xml
 <pluginManagement>
      <plugins>
        <plugin>
          <groupId>org.apache.maven.plugins</groupId>
          <artifactId>maven-antrun-plugin</artifactId>
          <version>${maven.ant.plugin}</version>
        </plugin>
        <plugin>
          <groupId>org.apache.maven.plugins</groupId>
          <artifactId>maven-deploy-plugin</artifactId>
          <version>${maven.deploy.plugin}</version>
        </plugin>
        <plugin>
          <groupId>org.apache.maven.plugins</groupId>
          <artifactId>maven-jar-plugin</artifactId>
          <version>${maven.jar.plugin}</version>
        </plugin>
 </plugins>
</pluginManagement>
```
**4. Enforcer plugin stops build for incompatible dependencies**

The Enforcer plugin provides goals to control certain environmental constraints such as Maven version, JDK version and OS family along with many more built-in rules and user created rules.
Link to plugin here:[Maven Enforcer Plugin](https://maven.apache.org/enforcer/maven-enforcer-plugin/)

**5. DO include version numbers for ALL plugins! Do not rely on Maven’s built in Super Pom plugin versions!**

### Best Practices for Spring Xml-based Configuration
* DO NOT use version numbers with the Spring schema namespaces
* Always use the classpath:/ prefix for consist-resource referencing
* Always use a single XML config file to bootstrap the application or tests
* Use the XML “id” attribute to identify a bean
* Use Constructor injection to promote thread safety
* Use Properties for configurable resources
* DO NOT use the SysOutOverSLF4J for anything other than migration

Reference : https://dzone.com/articles/enterprise-spring-framework

