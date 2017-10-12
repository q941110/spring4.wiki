```java
  @Bean
    public FreeMarkerConfigurer freemarkerConfigurer() {
        FreeMarkerConfigurer freemarkerConfigurer = new FreeMarkerConfigurer();
        freemarkerConfigurer.setTemplateLoaderPath("/WEB-INF/fmt");
        Properties properties = new Properties();
        properties.put("default_encoding", "UTF-8");
        freemarkerConfigurer.setFreemarkerSettings(properties);
        return freemarkerConfigurer;
    }

    @Bean
    public FreeMarkerViewResolver freemarkerViewResolver() {
        FreeMarkerViewResolver viewResolver = new FreeMarkerViewResolver();
        viewResolver.setContentType("text/html; charset=UTF-8");
        viewResolver.setSuffix(".ftl");
        viewResolver.setOrder(2);

        return viewResolver;
    }


출처: http://netframework.tistory.com/entry/23-View의-표현법-HTML [Programming is Fun]
```


```xml
<beans:bean id="freemarkerConfig" 
      class="org.springframework.web.servlet.view.freemarker.FreeMarkerConfigurer"> 
   <beans:property name="templateLoaderPath" value="/WEB-INF/syaku/views/"/> 
   <beans:property name="defaultEncoding" value="utf-8" /> 
   <beans:property name="freemarkerSettings"> 
      <beans:props> 
         <beans:prop key="number_format">0.####</beans:prop> 
      </beans:props> 
   </beans:property> 
</beans:bean> 
<beans:bean 
      class="org.springframework.web.servlet.view.freemarker.FreeMarkerViewResolver"> 
   <beans:property name="contentType" value="text/html; charset=utf-8" /> 
   <beans:property name="cache" value="true"/> 
   <beans:property name="prefix" value=""/> 
   <beans:property name="suffix" value=".html"/> 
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
<!DOCTYPE html>
<html lang="ko">
<head>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8">
<title>Hello JSP</title>
</head>
<body>
	<c:out value="<xmp>" escapeXml="true"></c:out>
	<h2>Hello! ${name}</h2>
	<div>JSP version</div>
</body>
</html>
```

```html
<form:inputText name="userName" value="${user.name}" />

<input type="text " name="userName" value="James Carrot" th:value="${user.name}" />

```

```property
home.welcome=안녕하세요! {0}
home.welcome=반가워요! {1}
```