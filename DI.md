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



코드 간결, 이해하기 쉽고 테스트하기 쉬워짐

결합성 높은 코드는 테스트/이해/재사용 어려움
DI가 객체 간 결합성 떨어트려줌
DI : 의존하는 객체를 외부에서 넣어주는 방식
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


## @ComponentScan
: 특정 패키지에 위치한 클래스를 스프링 빈으로 자동으로 등록하고 의존 자동설정을 통해서 각 빈 간의 의존을 처리하는 것?
스프링 컨테이너가 @Component 애노테이션이 적용된 클래스를 검색하여 빈으로 등록해줌.


## AOP
