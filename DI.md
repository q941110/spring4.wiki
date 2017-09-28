## Dependency Injection
- 의존 객체 직접 생성
1. 의존하는 타입을 로컬 변수로 정의 
```java
BufferedReader br = new BufferedReader(new FileReader(filePath));
```
2. 의존 객체를 필드로 정의 
```java
private Encryptor encryptor = new Encryptor();
```
- 의존 객체를 직접 생성하는 방식의 단점\
 : 개발 생산성이 낮아짐
\
\
\
- DI
 : 의존 객체를 외부로부터 전달받는 구현 방식
1. 생성자 주입
2. 필드주입
3. setter 주입



코드 간결, 이해하기 쉽고 테스트하기 쉬워짐 \

결합성 높은 코드는 테스트/이해/재사용 어려움 \
DI가 객체 간 결합성 떨어트려줌 \
DI : 의존하는 객체를 외부에서 넣어주는 방식 \
DI에서 의존 객체를 전달하는 방법은 크게 생성자 방식과 프로퍼티 설정 방식으로 구분
1. 생성자 방식
```java
public class FileEncryptor {
   private Encryptor encryptor;

   // 생성자를 통해서 의존 객체를 전달받음
   public FileEncryptor(Encryptor encryptor) {
      this.encryptor = encryptor;
   }
}
```
- 장점 : 객체를 생성하는 시점에 의존하는 객체를 모두 전달받을 수 있음
- 단점 : 파라미터의 이름만으로는 실제 타입을 알기 어려움, 파라미터 개수가 증가할후록 가독성 떨어짐
2. 프로퍼티 설정 방식
```java
public class FileEncryptor {
   private Encryptor encryptor;

   // set 메서드를 통해서 의존 객체를 전달받음
   public void setEncryptor(Encryptor encryptor) {
      this.encryptor = encryptor;
   }
}
```
- 장점 : 어떤 의존 객체를 설정하는지 메서드 이름으로 알 수 있음
- 단점 : 객체가 사용 가능하지 않은 상태일 수 있음 (객체를 생성한 뒤에 의존 객체가 모두 설정되었다고 보장할 수 없음)



## 스프링 컨테이너
스프링이 제공하는 컨테이너 – BeanFactory, ApplicationContext \
BeanFactory 계열의 인터페이스만 구현한 클래스는 단순히 컨테이너에서 객체를 생성하고 DI를 처리해주는 기능만을 제공한다. \
하지만 스프링을 사용하는 이유는 스프링이 DI 컨테이너이기 EOEOANSASK 아니다.  \
스프링이 제공하는 다양한 부가 기능(편리한 트랜잭션 처리, 자바 코드 기반 스프링 설정, 애노테이션을 사용한 빈 설정, 스프링을 이용한 웹 개발, 메시지 처리 등) 때문인데, 이러한 부가 기능을 사용하려면 ApplicationContext 계열을 사용해야 한다. 이런 이유로 BeanFactory를 사용하는 경우는 매우 드물며 ApplicationContext를 주로 사용.
* 빈 팩토리는 로딩 시 전부 올리고 어플리케이션컨텍스트는 레이지로딩?!

## [자바 코드를 이용한 DI 설정]
자바 코드를 이용한 설정은 XML을 이용한 설정보다 더 직관적. \
@Configuraion, @Bean 어노테이션 사용. 
```java
@Configuration
// 클래스를 스프링 설정으로 사용함을 의미
public class Config {

   @Bean
   // 메서드의 리턴 값을 빈 객체로 사용함을 의미
   public User user1() {
   // 메서드의 이름을 빈 객체 식별자로 이용
      return new User("choi", "1234");
   }
}
```
스프링은 @Configuraion 애노테이션이 붙은 클래스르 설정 정보로 사용한다. \
스프링이 제공할 빈 객체는 @Bean 애노테이션을 이용해서 지정. \
@Bean 애노테이션은 빈 객체를 생성하는 메서드에 적용. 

## 애노테이션을 이용한 객체 간 의존 자동 연결
 : 스프링은 개발자가 일일이 의존 정보를 설정하지 않아도 자동으로 스프링 빈 객체 간의 의존을 설정해주는 기능 제공. \
이 기능을 사용하면 스프링 코드 설정을 짧게 유지 가능.\
1. @Autowired
- 필드, 메서드, 생성자 등에 @Autowired 애노테이션이 적용되어 있으면 해당하는 타입의 스프링 빈 객체를 연결해줌. 
- 해당하는 타입의 빈 객체가 없을 경우 컨테이너 초기화과정에서 익셉션 발생시킴. \
익셉션을 발생시키지 않고 null로 값을 유지하고 싶을 경우 required 속성 값을 false로 지정하면 됨.
```java
   @Autowired(required = false)
   private Monitor monitor;
```

2. @Resource
- 이름을 기준으로 빈 객체를 선택하여 할당
```java
@Resource(name = "productSearchClientTFactory")
public void setSerarchClientFactory(SearchClientFactory searchClientFactory) {
  this.searchClientFactory = searchClientFactory;
}
```
- name 속성에 지정한 이름을 갖는 빈 객체가 존재하지 않으면 익셉션 발생
- name 속성 값을 지정하지 않을 경우 필드 이름이나 프로퍼티 이름 사용

3. @Inject
- 


## @ComponentScan
: 특정 패키지에 위치한 클래스를 스프링 빈으로 자동으로 등록하고 의존 자동설정을 통해서 각 빈 간의 의존을 처리하는 것? \
스프링 컨테이너가 @Component 애노테이션이 적용된 클래스를 검색하여 빈으로 등록해줌. \
스캔 대상 - @Component, @Controller, @Service, @Repository \



