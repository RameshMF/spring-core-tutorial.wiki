In this guide, we will learn how to develop Spring 4 MVC Hello World application, using java based configurations. No need to define xml base configurations. So lets start with step by step guide.

Tools and Technologies used :
* Spring 4.3.9.RELEASE (Spring-core, spring-context and spring-webmvc)
* Maven 3
* JDK 1.8
* Eclipse neon
* servlet-api 3.1.0
* apache tomcat 8.5

## Maven - pom.xml configuration
As we are using maven project. Let's define the spring 4.3.9.RELEASE (Spring-core, spring-context and spring-webmvc) specific maven dependencies.
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
	xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
	<modelVersion>4.0.0</modelVersion>
	<groupId>com.javadevsguide.springframework</groupId>
	<artifactId>spring-mvc-helloworld-example</artifactId>
	<packaging>war</packaging>
	<version>0.0.1-SNAPSHOT</version>
	<name>spring-mvc-helloworld-example Maven Webapp</name>
	<url>http://maven.apache.org</url>

	<properties>
		<spring.version>4.3.9.RELEASE</spring.version>
	</properties>

	<dependencies>
		<dependency>
			<groupId>junit</groupId>
			<artifactId>junit</artifactId>
			<version>3.8.1</version>
			<scope>test</scope>
		</dependency>

		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-core</artifactId>
			<version>${spring.version}</version>
		</dependency>
		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-context</artifactId>
			<version>${spring.version}</version>
		</dependency>

		<dependency>
			<groupId>org.springframework</groupId>
			<artifactId>spring-webmvc</artifactId>
			<version>${spring.version}</version>
		</dependency>

		<dependency>
			<groupId>javax.servlet</groupId>
			<artifactId>javax.servlet-api</artifactId>
			<version>3.1.0</version>
		</dependency>
		<dependency>
			<groupId>javax.servlet.jsp</groupId>
			<artifactId>javax.servlet.jsp-api</artifactId>
			<version>2.3.1</version>
		</dependency>

	</dependencies>
	<build>
		<finalName>spring-mvc-helloworld-example</finalName>
	</build>
</project>
```
## Spring Java Based Configuration (WebMvcConfigurerAdapter Configuration)
This configuration class is replacement of `spring-servlet.xml` file, Here we need to specify the component scanning and view resolver details.

`@EnableWebMvc` annotation is used to enable Spring MVC and which is equivalent to `<mvc:annotation-driven/>` in XML configuration.

`@Configuration` annotation imports the Spring MVC configuration from WebMvcConfigurationSupport and which is equivalent to spring xml configuration file.

`@ComponentScan` is equivalent to `<context:component-scan base-package="...">` used to look the beans and components classes.

```java
package com.javadevsguide.springmvc.javaconfig;

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.ComponentScan;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.DefaultServletHandlerConfigurer;
import org.springframework.web.servlet.config.annotation.EnableWebMvc;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurerAdapter;
import org.springframework.web.servlet.view.InternalResourceViewResolver;

@EnableWebMvc
@Configuration
@ComponentScan(basePackages = "com.javadevsguide.springmvc")
public class ApplicationConfigurerAdapter extends WebMvcConfigurerAdapter {

	@Override
	public void configureDefaultServletHandling(DefaultServletHandlerConfigurer configurer) {
		configurer.enable();
	}

	@Bean
	public InternalResourceViewResolver viewResolver() {
		InternalResourceViewResolver resolver = new InternalResourceViewResolver();
		resolver.setPrefix("WEB-INF/jsp/");
		resolver.setSuffix(".jsp");
		return resolver;
	}

}
```
## DispatcherServlet Configuration using java config (WebApplicationInitializer Configuration)
Earlier we used to define web.xml to declare the dispatcher related configurations. Now we are using 100% code base (annotation and java config ) approach to do the application configuration.

`WebApplicationInitializer` interface is implemented in `Servlet 3.0+`, which is used to configure the ServletContext programmatically rather than traditional web.xml-based approach.
```java
import javax.servlet.ServletContext;
import javax.servlet.ServletException;
import javax.servlet.ServletRegistration;

import org.springframework.web.WebApplicationInitializer;
import org.springframework.web.context.support.AnnotationConfigWebApplicationContext;
import org.springframework.web.servlet.DispatcherServlet;

public class DispatcherServletConfigInWebXML implements WebApplicationInitializer {

	public void onStartup(ServletContext container) throws ServletException {

		AnnotationConfigWebApplicationContext ctx = new AnnotationConfigWebApplicationContext();
		ctx.register(ApplicationConfigurerAdapter.class);
		ctx.setServletContext(container);

		ServletRegistration.Dynamic servlet = container.addServlet("dispatcher", new DispatcherServlet(ctx));

		servlet.setLoadOnStartup(1);
		servlet.addMapping("/");
	}
}
```
## Define Spring MVC Controller - HelloWorldController
Let's create a simple controller class `HelloWorldController` and annotate it with `@Controller`. The `@Controller` annotation indicates that a particular class serves the role of a controller

Now add hello() method along with `@RequestMapping` annotation. The dispatcher will scan such annotated classes for mapped methods and detect the respected `@RequestMapping` annotation.
```java
package com.javadevsguide.springmvc.helloworld;

import org.springframework.stereotype.Controller;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestMethod;
import org.springframework.web.servlet.ModelAndView;

@Controller
public class HelloWorldController {
	@RequestMapping(value = "/hello", method = RequestMethod.GET)
	public ModelAndView hello() {
		ModelAndView modelAndView = new ModelAndView("helloworld")
				.addObject("name", "Ramesh");
		return modelAndView;
	}
}
```
## Create Views - helloworld.jsp
```html
<%@ page language="java" contentType="text/html; charset=ISO-8859-1"
	pageEncoding="ISO-8859-1"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=ISO-8859-1">
<title>Spring 4 Hello World Example!!</title>
</head>
<body>
	<h1>Hello ${name}</h1>
</body>
</html>
```
## Output
Enter the URI http://localhost:8080/spring-mvc-helloworld-example in your browser, It will display the below output.



