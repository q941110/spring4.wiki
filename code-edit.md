```java
	@Bean 
	public FreeMarkerViewResolver freemarkerViewResolver() { 
		FreeMarkerViewResolver resolver = new FreeMarkerViewResolver(); 
		resolver.setCache(true); 
		resolver.setSuffix(".ftl"); 

                return resolver; 
	}
	
	@Bean 
	public FreeMarkerConfigurer freemarkerConfig() { 
	    FreeMarkerConfigurer freeMarkerConfigurer = new FreeMarkerConfigurer(); 
	    freeMarkerConfigurer.setTemplateLoaderPath("/WEB-INF/views/freemarker/");

	    return freeMarkerConfigurer; 
	}
```


```xml
<dependency>
	<groupId>org.thymeleaf</groupId>
	<artifactId>thymeleaf</artifactId>
	<version>3.0.3.RELEASE</version>
</dependency>
<dependency>
    	<groupId>org.thymeleaf</groupId>
   	<artifactId>thymeleaf-spring4</artifactId>
    	<version>3.0.3.RELEASE</version>
</dependency>



<bean id="freemarkerViewResolver"
  class="org.springframework.web.servlet.view.freemarker.FreeMarkerViewResolver"
  p:cache="templateEngine"
  p:suffix=".ftl" />

<bean id="freemarkerConfig" 
  class="org.springframework.web.servlet.view.freemarker.FreeMarkerConfigurer"
  p:templateLoaderPath="/WEB-INF/views/freemarker/" />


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
<!DOCTYPE html>
<html xmlns="http://www.w3.org/1999/xhtml" xmlns:th="http://www.thymeleaf.org">
<head>
<meta charset="UTF-8">
<title>Hello Thymeleaf</title>
</head>
<body>
	<h2><span th:text="${greeting}">Greeting</span></h2>
	<div>Thymeleaf Template</div>
</body>
</html>
```

```property
home.welcome=안녕하세요! {0}
home.welcome=반가워요! {1}
```

```ftl
<#ftl encoding="utf-8"/>

<html>

<head>
	<title>Hello Freemarker</title>
</head>
<body>
	<h2>${greeting}</h2>
	<div>Freemarker Template</div>
</body>

</html>

```