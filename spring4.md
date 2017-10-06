# 1.1 자바개발 간소화
스프링은 오픈 소스 프레임워크로서 엔터프라이즈 애플리케이션 개발의 복잡함을 해소하기 위해 만들어졌다. \
스프링은 EJB로만 할 수 있었던 작업을 평범한 자바빈을 사용해서 할 수 있게 해준다. 스프링을 사용하는 모든 자바 애플리케이션은 간소함, 테스트 용이성, 낮은 결합도라는 이득을 얻었다.

스프링의 목적은 '자바 개발 간소화'! \
자바 복잡도 간소화를 지원하기 위해 스프링은 네 가지 주요 전략을 사용한다.
```
- POJO를 이용한 가볍고 비침투적인 개발
* 침투적 개발 : 바탕이 되는 기술을 사용하는 클래스, 인터페이스, API 등을 코드에 나타내며 종속객체 주입을 명시적으로 고려하는 방법. 
               복잡함을 가중시킴.
* 비침투적 개발 : 코드에 직접 나타내지 않는 방법. 복잡함 분리 가능.

- DI와 인터페이스 지향을 통한 느슨한 결합도

- 애스팩트와 공통 규약을 통한 선언적 프로그래밍

- 애스팩트와 템플릿을 통한 반복적인 코드 제거
```
스프링이 수행하는 거의 모든 작업은 이 네 가지 전략 중 하나 이상에 속한다.

## 스프링이 POJO 지향 개발을 통해 어떻게 침투적 개발을 최소화 하는가
스프링은 API를 이용하여 애플리케이션 코드의 분산을 가능한 막는다. 스프링은 스프링에 특화된 인터페이스 구현이나 스프링 자체에 의존성이 높은 클래스 확장을 거의 요구하지 않는다.
```java
public class HelloWorldBean {
   public String sayHello() {
      return "Hello World";
   }
}
```
보다시피 이것은 간단하고 흔한 자바 클래스, 즉 POJO다. 이 클래스는 스프링 애플리케이션 외에서도 잘 동작한다.

스프링이 POJO에 힘을 불어넣는 방법 중 하나는 DI를 활용한 조립이다. DI를 통해 애플리케이션 객체 상호 간의 결합도를 낮추는 방법을 알아보자.

## DI 
  프로젝트에 DI를 적용함으로써 코드가 훨씬 간단하고, 이해하기 쉽고, 테스트하기 쉽다. \
  실제 애플리케이션에서는 두 개 이상의 클래스가 서로 협력하여 비지니스 로직을 수행한다. 이때 각 객체는 협력하는 객체에 대한 레퍼런스를 얻을 책임이 있다. 그 결과, 결합도가 높아지고 테스트하기 힘든 코드가 만들어지기 쉽다. 
  결합도 높은 코드는 한편으로 테스트와 재활용이 어렵고 이해하기도 어려우며, 오류를 하나 수정하면 다른 오류가 발생하는 경향이 있다. 반면에 전혀 결합이 없는 코드는 아무것도 할 수 없다. 무언가 쓸 만한 일을 하려면 클래스들끼리 어떻게든 서로 알고 있어야 한다. 결합은 필요하지만 주의해서 관리해야 한다. \
  DI를 이용하면 객체는 시스템에서 각 객체를 조율하는 제3자에 의해 생성 시점에 종속객체가 부여된다. 객체는 종속객체를 생성하거나 얻지 않는다. 즉, 종속객체는 종속객체가 필요한 객체에 주입된다. 

DI를 통해 종속된 클래스를 수정하지 않으면서도 종속성 수정이 가능하다. \
스프링 애플리케이션에서 Application context는 빈에 관한 정의들을 바탕으로 빈들을 엮어 준다. 스프링 어플리케이션 컨텍스트는 애플리케이션을 구성하는 객체의 생성과 와이어링을 전적으로 책임진다. 


어플리케이션 컴포넌트 간의 관계를 정하는 것을 **와이어링(wiring)** 이라고 한다. 스프링에서 컴포넌트를 와이어링 하는 방법에는 xml, 등이 있다.

## Aspect 적용
DI가 소프트웨어 컴포넌트의 결합도를 낮춰 준다면, 애스팩트 지향 프로그래밍은 애플리케이션 전체에 걸쳐 사용되는 기능을 재사용할 수 있는 컴포넌트에 담는다. \
애스팩트 지향 프로그래밍은 소프트웨어 시스템 내부의 관심사들을 서로 분리하는 기술이라고 설명한다. 시스템은 보통 특정한 기능을 책임지는 여러 개의 컴포넌트로 구성된다. 그러나 각 컴포넌트는 대체로 본연의 특정한 기능 외에 로깅이나 트랜잭션 관리, 보안 등의 시스템 서빗도 수행해야 하는 경우가 많다. 이러한 시스템 서비스는 시스템의 여러 컴포넌트에 관련되는 경향이 있으므로 **횡단 관심사(cross-cutting concerns)** 라고 한다. \
이러한 관심사가 여러 컴포넌트에 퍼지게 되면 코드는 다음 두 가지 차원에서 복잡해진다.
- 시스템 전반에 걸친 관심사를 구현하는 코드가 여러 컴포넌트에서 중복되어 나타난다. 관심사의 구현을 변경해야 하는 경우 여러 컴포넌트를 모두 변경행 한다.
- 컴포넌트의 코드가 본연의 기능과 관련 없는 코드로 인해 지저분해진다.
AOP는 시스템 서비스를 모듈화해서 컴포넌트에 선언적으로 적용한다. AOP를 이용하면 시스템 서비스에 대해서는 전혀 알지 못하지만, 응집도가 높고 본연의 관심사에 집중하는 컴포넌트를 만든다. 다시말해, 애스팩트는 확실히 POJO를 단순화시킨다.

![aop](http://postfiles5.naver.net/20130708_164/acatholic_1373287102068gtx4W_PNG/aop2.PNG?type=w2)
애스팩트를 애플리케이션의 여러 컴포넌트를 덮는 담요처럼 생각하면 개념을 잡는 데 도움된다. 이 그림에서 애플리케이션의 핵심은 비즈니스 기능을 구현하는 모듈들로 구성되어 있고, AOP를 이용해서 이 핵심 애플리케이션 위에 추가적인 기능을 여러 겹으로 덮고 있다. 이때 핵심 기능을 구현하는 모듈에는 아무런 변화도 가하지 않고 추가적인 기능을 선언적으로 적용한다. 이 개념은 매우 강력한 개념으로서 보안, 트랜잭션, 로깅 등을 처리하고, 애플리케이션의 핵심 비즈니스 로직이 지저분해지는 것을 막는다. 

* http://blog.naver.com/acatholic/90176627945

## 템플릿을 이용한 상투적인 코드 제거
**상투적인 코드(boilerpate code)** 란, 공통 작업이나 간단한 작업을 위해 반복적으로 작성해야 하는 코드이다. \
대표적인 예는 데이터베이스에서 데이터를 조회하는 JDBC 작업이다. 
```java
public Employee getEmployeeById(long id) {
   Connection conn = null;
   PreparedStatement stmt = null;
   ResultSet rs = null;
   try {
      conn = dataSource.getConnection();
      stmt = conn.prepareSatement (
             "SELECT id, firstname, lastname, salary " +
             "FROM employee " +
             "WHERE id = ?");  // 직원 조회
      stmtsetLong(1, id);
      rs = stmt.executeQuery();
      Employee employee = null;
      if (rs.next()) {
         employee = new Employee(); // 데이터로붜 객체 생성
         employee.setId(rs.getLong("id"));
         employee.setFirstName(rs.getString("firstname"));
         employee.setLastName(rs.getString("lastname"));
         employee.setSalary(rs.getBigDecimal("salary"));
      }
      return employee;
   } catch (SQLException e) {
   
   } finally {
      if (rs != null) { // 정리 작업
         try {
            rs.close();
         } catch (SQLException e) {}
      }
      if (stmt != null) { 
         try {
            stmt.close();
         } catch (SQLException e) {}
      }
      if (conn != null) { // 정리 작업
         try {
            conn.close();
         } catch (SQLException e) {}
      }
   }
   return null;
}
```
직원 조회를 위해 수행하는 작업은 극히 일부분이고 대부분은 JDBC의 상투적인 코드다. \
상투적인 코드 작업에 JDBC만 있는 것은 아니다. 많은 기능은 종종 유사한 상투적인 코드를 요구한다. \
스프링은 템플릿에 상투적인 코드를 캡슐화하여 반복적인 코드를 제거하는 방법을 찾는다. JdbcTemplate은 전통적인 JDBC에서 필요한 모든 형식 없이도 데이터베이스 작업을 수행할 수 있게 한다. \
JdbcTemplate을 사용하여 getEmployeeById() 메소드를 재작성하면 다음과 같다.
```java
public Employee getEmployeeById(long id) {
   return jdbcTemplate.queryForObject(
         "SELECT id, firstname, lastname, salary " +
         "FROM employee " +
         "WHERE id = ?",
         new RowMapper<Employee>() {
            public Employee mapRow(ResultSet rs, int rowNum) throws SQLException { // 결과를 객체에 매핑
               Employee employee = new Employee();
               employee.setId(rs.getLong("id"));
               employee.setFirstName(rs.getString("firstname"));
               employee.setLastName(rs.getString("lastname"));
               employee.setSalary(rs.getBigDecimal("salary"));
               
               return employee;
            }
         }, id); // 쿼리 파라미터 지정
}
```
새롭게 수정된 getEmployeeById()는 간단하면서도 실제로 데이터베이스에서 직원을 조회하는 작업에 초점을 맞춘다. 이전에 보였던 JDBC의 상투적인 코드가 보이지 않고 모든 것을 템플릿 내부에서 처리한다.
* RowMapper : 결과 집합 데이터를 도메인 객체에 매핑

지금까지 POJO 지향 개발, DI, 애스팩트 그리고 템플릿을 이용하여 자바 개발의 복잡성을 공격하는 방법을 살펴보았다. 이제 애플리케이션의 빈이 위치하는 스프링 컨테이너를 살펴보자.

# 1.2 빈을 담는 그릇, 컨테이너
스프링 기반 애플리케이션에서는 스프링 컨테이너 안에서 객체가 태어나고, 자라고, 소멸한다. 스프링 컨테이너는 객체를 생성하고 서로 엮어주고, 전체 생명주기를 관리한다. \
스프링 컨테이너는 스프링 프레임워크의 핵심부에 위치한다. 스프링 컨테이너는 종속객체 주입을 이용해서 애플리케이션을 구성하는 컴포넌트를 관리하며, 협력 컴포넌트 간 연고나관계의 형성도 여기에서 이뤄진다. 이로 인해서 객체들은 더 명확하고, 이해하기 쉬우며, 재사용을 촉진하고, 단위 테스트가 용이해진다. \
스프링에는 여러 컨테이너 구현체가 존재하며, 이들은 크게 두 가지로 분류된다. 첫 번째 부류는 **Bean Factory** 로, 이는 DI에 대한 기본적인 지원을 제공하는 가장 단순한 컨테이너다. 두 번째 부류는 **Application Context** 로, 빈 팩토리를 확장해 프로퍼티 파일에 텍스트 메시지를 읽고 해당 이벤트 리스너에 대한 애플리케이션 이벤트 발행 같은 애플리케이션 프레임워크 서비스를 제공하는 컨테이너다. \
스프링으로 작업할 때 두 가지 중에 아무거나 사용해도 상과넚지만 빈 팩토리는 대부분의 애플리케이션에 대하여 지나치게 저수준의 기능을 제공한다. 따라서 빈 팩토리보다는 애플리케이션 컨텍스트를 더 선호한다

* 빈 팩토리와 어플리케이션 컨텍스트 차이

## Application Context
스프링에는 다양한 종류의 어플리케이션 컨텍스트가 있다. 대표적인 것들은 다음과 같다.
- AnnotationConfigApplicationContext : 하나 이상의 자바 기반 설정 클래스에서 스프링 애플리케이션 컨텍스트를 로드한다.
- AnnotationConfigWebApplicationContext : 하나 이상의 자바 기반 설정 클래스에서 스프링 웹 애플리케이션 컨텍스트를 로드한다.
- ClassPathXmlApplicationContext : 클래스패스에 위치한 XML 파일에서 컨텍스트 정의 내용을 로드한다.
- FileSystemXmlApplicationContext : 파일 시스템에서, 즉 파일 경로로 지정된 XML 파일에서 컨텍스트 정의 내용을 로드한다.
 
