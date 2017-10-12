```java
@GetMapping("/index")
public String viewIndex(Model model){
    model.addAttribute("greeting","Hello!");
		
    return "index";
}
```


```xml
<beans:bean id="freemarkerConfig" 
      class="org.springframework.web.servlet.view.freemarker.FreeMarkerConfigurer"> 
   <beans:property name="templateLoaderPath" value="/WEB-INF/fmt"/> 
   <beans:property name="defaultEncoding" value="utf-8" /> 
</beans:bean> 

<beans:bean 
      class="org.springframework.web.servlet.view.freemarker.FreeMarkerViewResolver"> 
   <beans:property name="contentType" value="text/html; charset=utf-8" /> 
   <beans:property name="suffix" value=".ftl"/> 
</beans:bean>



<!-- https://mvnrepository.com/artifact/org.freemarker/freemarker -->
<dependency>
    <groupId>org.freemarker</groupId>
    <artifactId>freemarker</artifactId>
    <version>2.3.20</version>
</dependency>

```

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN" "http://www.w3.org/TR/html4/loose.dtd">
<html>
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>Hello JSP</title>
</head>
<body>
     <h2>${greeting}</h2>
     <div>JSP Template</div>
</body>
</html>
```

```html
<html xmlns="http://www.w3.org/1999/xhtml" xmlns:th="http://www.thymeleaf.org">  
   <head>
      <meta http-equiv="Content-Type" content="text/html; charset=UTF-8"></meta>
      <title>Hello Thymeleaf</title>
   </head>
   <body>
      <h2>${greeting}</h2>
      <div>Thymeleaf Template</div>

	<h2>Hello! <span th:text="${greeting}">Greeting</span></h2>
	<div>Thymeleaf version</div>
   </body>
</html>


```

```property
home.welcome=안녕하세요! {0}
home.welcome=반가워요! {1}
```