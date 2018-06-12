In this guide, we’ll explore Spring Web annotations from the **org.springframework.web.bind.annotation** package.

### @RequestMapping Annotation
Simply put, `@RequestMapping` marks request handler methods inside `@Controller` classes; it can be configured using:

path, or its aliases, name, and value: which URL the method is mapped to
method: compatible HTTP methods
params: filters requests based on presence, absence, or value of HTTP parameters
headers: filters requests based on presence, absence, or value of HTTP headers
consumes: which media types the method can consume in the HTTP request body
produces: which media types the method can produce in the HTTP response body
Here’s a quick example of what that looks like:
```java

@Controller
class UserController {
     @RequestMapping(value = "/users/home", method = RequestMethod.GET)
    String home() {
        return "home";
    }
}
```
We can provide default settings for all handler methods in a @Controller class if we apply this annotation on the class level. The only exception is the URL which Spring won’t override with method level settings but appends the two path parts.

For example, the following configuration has the same effect as the one above:

```java
@Controller
@RequestMapping(value = "/users", method = RequestMethod.GET)
class VehicleController {
 
    @RequestMapping("/home")
    String home() {
        return "home";
    }
}
Moreover, `@GetMapping, @PostMapping, @PutMapping, @DeleteMapping, and @PatchMapping` are different variants of `@RequestMapping` with the HTTP method already set to GET, POST, PUT, DELETE, and PATCH respectively.

These are available since Spring 4.3 release.

### @RequestBody
Let’s move on to @RequestBody – which maps the body of the HTTP request to an object:

```java
@PostMapping("/save")
void saveVehicle(@RequestBody Vehicle vehicle) {
    // ...
}
```
The deserialization is automatic and depends on the content type of the request.

### @PathVariable
Next, let’s talk about @PathVariable.

This annotation indicates that a method argument is bound to a URI template variable. We can specify the URI template with the @RequestMapping annotation and bind a method argument to one of the template parts with @PathVariable.

We can achieve this with the name or its alias, the value argument:

```java
@RequestMapping("/{id}")
Vehicle getVehicle(@PathVariable("id") long id) {
    // ...
}
```
If the name of the part in the template matches the name of the method argument, we don’t have to specify it in the annotation:
```java
@RequestMapping("/{id}")
Vehicle getVehicle(@PathVariable long id) {
    // ...
}
```
Moreover, we can mark a path variable optional by setting the argument required to false:

```java
@RequestMapping("/{id}")
Vehicle getVehicle(@PathVariable(required = false) long id) {
    // ...
}
```
### @RequestParam
We use @RequestParam for accessing HTTP request parameters:

```java
@RequestMapping
Vehicle getVehicleByParam(@RequestParam("id") long id) {
    // ...
}
```
It has the same configuration options as the @PathVariable annotation.

In addition to those settings, with @RequestParam we can specify an injected value when Spring finds no or empty value in the request. To achieve this, we have to set the defaultValue argument.

Providing a default value implicitly sets required to false:
```java
@RequestMapping("/buy")
Car buyCar(@RequestParam(defaultValue = "5") int seatCount) {
    // ...
}
```
Besides parameters, there are other HTTP request parts we can access: cookies and headers. We can access them with the annotations @CookieValue and @RequestHeader respectively.

We can configure them the same way as @RequestParam.

## Response Handling Annotations
In the next sections, we will see the most common annotations to manipulate HTTP responses in Spring MVC.

###  @ResponseBody
If we mark a request handler method with @ResponseBody, Spring treats the result of the method as the response itself:

```java
@ResponseBody
@RequestMapping("/hello")
String hello() {
    return "Hello World!";
}
```
If we annotate a @Controller class with this annotation, all request handler methods will use it.

### @ExceptionHandler
With this annotation, we can declare a custom error handler method. Spring calls this method when a request handler method throws any of the specified exceptions.

The caught exception can be passed to the method as an argument:

```java
@ExceptionHandler(IllegalArgumentException.class)
void onIllegalArgumentException(IllegalArgumentException exception) {
    // ...
}
```
### @ResponseStatus
We can specify the desired HTTP status of the response if we annotate a request handler method with this annotation. We can declare the status code with the code argument, or its alias, the value argument.

Also, we can provide a reason using the reason argument.

We also can use it along with @ExceptionHandler:

```java
@ExceptionHandler(IllegalArgumentException.class)
@ResponseStatus(HttpStatus.BAD_REQUEST)
void onIllegalArgumentException(IllegalArgumentException exception) {
    // ...
}
```
For more information about HTTP response status, please visit this article.

7. Other Web Annotations
Some annotations don’t manage HTTP requests or responses directly. In the next sections, we’ll introduce the most common ones.

###  @RestController
The @RestController combines @Controller and @ResponseBody.

Therefore, the following declarations are equivalent:

```
@Controller
@ResponseBody
class VehicleRestController {
    // ...
}
```
```java
@RestController
class VehicleRestController {
    // ...
}
```
###  @ModelAttribute
With this annotation we can access elements that are already in the model of an MVC @Controller, by providing the model key:

```java
@PostMapping("/assemble")
void assembleVehicle(@ModelAttribute("vehicle") Vehicle vehicleInModel) {
    // ...
}
```
Like with @PathVariable and @RequestParam, we don’t have to specify the model key if the argument has the same name:

```java
@PostMapping("/assemble")
void assembleVehicle(@ModelAttribute Vehicle vehicle) {
    // ...
}
```
Besides, @ModelAttribute has another use: if we annotate a method with it, Spring will automatically add the method’s return value to the model:

```java
@ModelAttribute("vehicle")
Vehicle getVehicle() {
    // ...
}
```
Like before, we don’t have to specify the model key, Spring uses the method’s name by default:

```java
@ModelAttribute
Vehicle vehicle() {
    // ...
}
```
Before Spring calls a request handler method, it invokes all @ModelAttribute annotated methods in the class.
