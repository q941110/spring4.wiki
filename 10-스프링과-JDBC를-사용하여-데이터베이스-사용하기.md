## JDBC 드라이버 기반 데이터 소스
스프링에서 설정할 수 있는 가장 단순한 데이터 소스는 JDBC 드라이버를 통해 정의된 것이다. 스프링이 제공하는 데이터 소스 클래스는 다음과 같다.
- DriverManagerDataSource : 애플리케이션이 커넥션을 요청할 떄마다 새로운 커넥션 반환
- SimpleDriverDataSource : 직접 JDBC 드라이버를 사용하는 경우를 제외하면 DriverManagerData와 거의 동일
- SingleConnectinDataSoucrce :  커넥션을 요청하면 항상 동일한 커넥션을 반환

이러한 데이터 소스를 설정하는 방법은 다음과 같다.
```java
@Bean
public DataSource dataSource() {
   DriverManagerDataSource ds = new DriverManagerDataSource();
   ds.setDriverClassName("com.mysql.jdbc.Driver");
   ds.setUrl("jdbc:mysql://localhost:3306/myWeb");
   ds.setUsername("root");
   ds.setPassword("1234");
   
   return ds;
}
``` 

```xml
<bean id="dataSource"
   class="org.springframework.jdbc.datasource.DriverManagerDataSource"
   p:driverClassName="com.mysql.jdbc.Driver"
   p:url="jdbc:mysql://localhost:3306/myWeb"
   p:username="root"
   p:password="1234" />
```
