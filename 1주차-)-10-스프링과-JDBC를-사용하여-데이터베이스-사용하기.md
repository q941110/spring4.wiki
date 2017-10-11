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

## JDBC 템플릿
```java
private static final String SQL_INSERT_USER = 
      "INSERT INTO user (username, password, email) values (?, ?, ?)";
private DataSource dataSource;

public void addUser(User user) {
   Connection conn = null;
   PreparedStatement stmt = null;

   try {
      conn = dataSource.getConnection();
      stmt = conn.prepareStatement(SQL_INSERT_USER);
      
      stmt.setString(1, user.getUsername());
      stmt.setString(2, user.getPassword());
      stmt.setString(3, user.getEmail());
      stmt.execute();
   } catch (SQLExveption e) {
      // 예외처리
   } finally {
      try {
         if (stmt != null) {
            stmt.close();
         }
         if (conn != null) {
            conn.close();
         }
      } catch (SQLException e) {
         // 예외처리
      }
   }
```

```java
private static final String SQL_UPDATE_USER = 
      "UPDATE user SET password = ?, email = ? " +
      "WHERE username = ?";
private DataSource dataSource;

public void editUser(User user) {
   Connection conn = null;
   PreparedStatement stmt = null;

   try {
      conn = dataSource.getConnection();
      stmt = conn.prepareStatement(SQL_UPDATE_USER);
      
      stmt.setString(1, user.getPassword());
      stmt.setString(2, user.getEmail());
      stmt.setString(3, user.getUsername());
      stmt.execute();
   } catch (SQLExveption e) {
      // 예외처리
   } finally {
      try {
         if (stmt != null) {
            stmt.close();
         }
         if (conn != null) {
            conn.close();
         }
      } catch (SQLException e) {
         // 예외처리
      }
   }
```
JDBC 템플릿을 사용하면 코드가 훨씬 간결해진다. \
스프링은 다음과 같은 JDBC 템플릿 클래스를 제공한다.
- JdbcTemplate : 스프링의 가장 기본적인 JDBC 템플릿으로서, Indexed parameter 기반의 쿼리를 통해 데이터베이스를 쉽게 엑세스하는 기능을 제공한다.
- NamedParameterJdbcTemplate : SQL과 값들을 named parameter로 바인딩하여 쿼리를 수행할 수 있게 해주는 JDBC 템플릿 클래스다.

### NamedParameterJdbcTemplate을 사용하여 데이터 추가하기
모든 JdbcTemplate은 DataSource가 있어야 작동한다. 다음과 같이 빈을 설정하면 된다.
```java
@Bean
public NamedParameterJdbcTemplate jdbcTemplate(DataSource dataSource) {
   return new NamedParameterJdbcTemplate(dataSource);
}
```

코드는 다음과 같이 바뀔 수 있다.
```java
private static final String INSERT_USER = 
        "INSERT INTO user (username, password, email) " +
        "VALUES (":username, :password, :email)";

public void addUser(User user) {
   Map<String, Object> param = new HashMap<String, Object>();

   param.put("username", user.getUsername());
   param.put("password", user.getPassword());
   param.put("email", user.getEmail());

   jdbcOperations.update(INSERT_USER, param);
}
```

## 요약
JDBC는 자바로 관계형 데이터를 다루기 위한 가장 기본적인 방법이다. 그러나 다루기 힘들다. .....