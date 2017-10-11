# 다양한 스프링 MVC 설정

## 서블릿과 필터 추가하기
자바 기반의 초기화 방식에서 동작시킬 때의 장점은 사용자가 원하는 대로 초기화 클래스를 정의한다는 것이다. 따라서 웹 컨테이너에 추가적인 컴포넌트를 등록한다면, 새로운 초기화 클래스를 생성하기만 하면 된다. 가장 쉬운 방법으 스프링의 WebApplicationInitializer 인터페이스를 구현하는 것이다. 

다음 코드는 서블릿을 등록하는 WebApplicationInitializer의 구현 예제이다.
```java
public class MyServletInitializer implements WebApplicationInitializer {

   @Override
   public void onStartup(ServletContext servletContext) throws ServletException {
      Dynamic myServlet = servletContext.addServlet("myServlet", MyServlet.class); // 서브릿 등록
      myServlet.addMapping("/custom/**");  // 서블릿 매핑
   }
}
```
서블릿 3.0 컨테이너로 배포할 때 WebApplicationInitializer는 자바로 서블릿, 필터, 리스너를 등록하기 위한 일반적인 방법이다. 하지만 필터를 등록하여 단순히 DispatcherServlet에만 매핑한다면, 간단하게 AbstractAnnotationConfigDispatcherServletInitializer를 사용하면 된다.

다수의 필터를 DispatcherServlet에 매핑하기 위해 필요한 것은 AbstractAnnotationConfigDispatcherServletInitializer의 getServletFilters() 메소드 오버라이드다. 
```java
@Override
protected Filter[] getServletFilters() {
   return new Filter[] { new MyFilter() };
}
```