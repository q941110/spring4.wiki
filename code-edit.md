```java
public class MovieTheater{
   private MovieFinder movieFinder;  

   public void setMovieFinder(MovieFinder movieFinder){
      this.movieFinder = movieFinder;
   }
}

public class MovieTheater{
   private MovieFinder movieFinder;

   public MovieTheater(MovieFinder movieFinder){
      this.movieFinder = movieFinder;
   }
}
```


```xml
<bean id="MovieTheater" class="movies.MovieTheater">
    <constructor-arg ref="MovieFinder"/>    
</bean>

<bean id="MovieFinder" class="movies.MovieFinder"/>



<bean id="exampleBean" class="movies.ExampleBean">
    <property name="movieFinder" ref="MovieFinder"/>
</bean>

<bean id="MovieFinder" class="movies.MovieFinder"/>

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