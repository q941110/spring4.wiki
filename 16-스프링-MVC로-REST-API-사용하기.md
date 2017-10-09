# REST
SAOP 기반의 웹 서비스의 단점을 언급하며 대안으로 REST가 거론되고 있다.

## REST의 기본 개념
REST는 평범한 HTTP URL을 통해 호출된다. \
REST는 리소스 지향적이고 애플리케이션을 표현하는 객체와 명사를 강조한다. \
또한 URL이 REST에서 핵심 역할을 수행하긴 하지만, 전체 내용의 일부분일 뿐이다. REST에 대한 모든 것을 이해하려면 REST의 약어를 분리해 살펴보면 도움된다.
- 표현(Representational) : REST의 리소스는 XML, JSON, HTML을 포함하여 리소스 사용자에게 가장 접합한 형식으로 표현한다.
- 상태(State) : REST와 작업할 경우 리소스에 대해 취할 수 있는 액션보다 리소스의 상태에 대해 더 많은 관심을 둔다.
- 전달(Transfer) : REST는 한 애플리케이션에서 다른 애플리케이션으로 어떤 표현 형식으로 리소스 데이터 전달을 포함한다.
좀 더 간단히 말하면, REST는 가장 적합한 형식이 무엇이든 간에 서버에서 클라이언트로(또는 반대로) 리소스의 상태를 전달하는 것ㅇ다.

REST에서는 동작이 HTTP 메소드에 의해서 정의된다.
- CREATE -> POST
- SELECT -> GET
- UPDATE -> PUT
- DELETE -> DELETE

### 스프링이 REST를 지원하는 방법
현재 스프링 4.0이 REST 리소스 개발을 지원하는 방법은 다음과 같다.
- 컨트롤러는 REST의 네 가지 주요 메소드인 GET, POST, DELETE, PUT을 포함하여 HTTP 메소드에 대한 요청을 처리한다.
- @PathVariavle 애너테이션은 컨트롤러가 경로의 일부분에 변수 입력이 있는 URL에 대한 요청을 처리할 수 있도록 한다.
- 리소스는 XML, JSON, Atom 리고 RSS 같은 데이터 모델 렌더링을 위한 새로운 뷰 구현을 포함하여 스프링의 뷰와 뷰 리졸버를 이용해 다양한 방식으로 표햔한다.
- 새로운 @ReponseBody 애너테이션은 HTTP 데이터를 컨트롤러의 핸들러 메소드에 전달하는 자바 객체로 변환한다.
- RestTemplate은 클라이언트 측의 REST 리소스 사용을 간소화한다.


## REST 엔드포인트 만들기
REST를 위한 스프링의 지원 중 하나는 RESTful 컨트롤러 생성이다. \

스프링은 리소스의 자바 표현을 클라이언트에게 전달될 표현으로 변환하는 두 가지 방법을 제공한다.
- 콘텐츠 협상 : 모델이 클라이언트에 제공되는 표현으로 렌더링될 수 있도록 뷰가 선택된다.
- 메시지 변환 : 메시지 변환기는 컨트롤러에서 변환된 객체를 클라이언트에 제공되는 표현으로 변경한다.

### 콘텐츠 협상
스프링의 ContentNegotiatingViewResolver는 클라이언트가 고려하려는 콘텐츠 타입을 선택하는 특별한 뷰 리졸버다. 다음과 같이 설정된다.
```java
@Bean
public ViewResolver cnViewResolver() {
   return new ContentNegotiatingViewResolver();
}
```
ContentNegotiatingViewResolver의 동작 방식을 이해하려면 콘텐츠 협상의 두 단계를 알아야 한다.



### 메시지 변환
(*이게 간단하니까 이것만 설명?)
메시지 변환은 컨트롤러에 의해서 만들어지는 데이터를 클라이언트에 제공되는 표현으로 변환시키기 위한 보다 직접적인 방법을 제공한다. 메시지 변환을 사용할 떄, DispatcherServlet은 뷰에 대해 데이터 모델을 전달하는 동작을 신경 쓰지 않는다. 실제로 모델도 존재하지 않고 뷰도 없다. 컨트롤러에 의해서 만들어지는 데이터만 존재한다. 

스프링은 다양한 메시지 변환기를 가진다.
* p.518 표

예를 들어, 클라이언트가 요청의 Accept 헤더를 통해 application/json을 받을 수 있음을 나타낸다고 가정하자. Jackson JSON 라이브러리가 애플리케이션의 클래스패스에 있다고 가정하면, 핸들러 메소드에서 반환된 객체는 클라이언트에 반환되는 JSON 표현으로의 변환을 위해 MappingJacksonHttpMessageConverter에 할당된다. 반면에 요청 헤더가 클라이언트는 text/xml을 선호한다고 나타내면, Jaxb2RootElemetHttpMessageConverter가 클라이언트에 대한 XML 응답을 생성하는 작업을 수행한다.

HTTP 메시지 변환기 중 세 개는 기본적으로 등록된다. 따라서 사용하기 위한 스프링 설정은 필요 없다. 하지만 이를 지원하기 위해 별도의 라이브러리를 추가해야 할 수도 있다.

#### RequestBody에서 리소스 상태 반환
일반적으로 핸들러 메소드는 String 이외의 다른 자바 객체를 반환하면 이 객체는 결국 뷰에 렌더링할 모델이 된다. 하지만 메시지 변환을 적용하면 스프링을 통해 일반 모델/뷰를 스킵할 수 있고, 대신 메시지 변환기를 사용한다. 가장 간단한 방법은 @ResponseBody를 사용하여 컨트롤러 메소드를 애너테이션하는 것이다.
```jaa
@ResponseBody 코드 예제
```
@ResponseBody 애너테이션은 반환된 객체를 리소스로서 클라이언트에 보내고, 클라이언트가 사용 가능한 표현 형태로 변환한다. 좀 더 특정하게 말하면 DispatcherSerlet은 요청의 Accept 헤더를 고려하고, 원하는 표현을 클라이언트에 제공하고, 메시지 변환기를 찾는다. \
메시지 변환기는 컨트롤러로부터 반환된 리스트를 JSON 도큐먼트 형태로 변경한다.
```json
[
   {
      "id": 42,
      "message": "Hello World!",
      "time": 1400389200000
   },
   {
      "id": 43,
      "message": "Bye",
      "time": 1400475600000
   }
]
```

### 메시지 변환을 위한 기본 컨트롤러
@ResponseBody와 @RequestBody 애너테이션은 요청을 처리할 때 스프링 메시지 변환기를 사용하기 위한 간결하지만 강력한 방법을 제공한다. 그러나 여러 메소드를 지원하는 컨트롤러를 작성한다면 모든 메소드는 메시지 변환을 사용하고 애너테이션들은 반복적으로 사용된다. \
스프링 4.0은 이를 지원하기 위한 @RestController 애너테이션을 도입한다. @RestController를 사용하여 컨트롤러 클래스를 에너테이션한다면, 스프링은 메시지 변환을 컨트롤러의 모든 핸들러 메소드에 적용한다.
```java
@RestContoller 예제
```

## REST 리소스 사용하기
클라이언트로서 REST 리소스를 사용하기 위해서는 많은 작업이 필요하다. \
예를 들어 페이스북의 그래프 API로부터 페이스북 프로파일을 가져오기 위한메소드를 작성한다고 해보자.
```java
public Profile fetchFacebookProfile(String id) {
  try {
      HttpClient client = HttpClients.createDefault();

      HttpGet request = new HttpGet("http://graph.facebook.com/" + id);
      request.setHeader("Accept", "allication/json");

      HttpResponse response = client.execute(request);

      HttpEntity entity = response.getEntity();
      ObjectMapper mapper = new ObjectMapper();
    
      return mapper.readValue(entity.getContent(), Profile.class);
   } catch (IOException e) {
      throws new RuntimeException(e);
   }
}
```
페이스북 프로파일을 가져오기 위한 작업은 그리 많지 않다. JdbcTemplate이 JDBC 데이터 엑세스 동작의 일부를 처리하듯이 RestTemplate이 RESTful 리소스 사용의 일부를 처리해준다.

### RestTemplate 동작 살펴보기
RestTemplate은 REST 리소스와 상호연동하는 여러 메소드를 정의하고, 대부분의 메소드는 HTTP 메소드에 매핑된다. \
다음의 표는 RestTemplate에 의해서 제공되는 11개의 고유동작을 나타낸다. 10개는 세 가지의 메소드 변형으로 오버로드되며, 11번째는 6가지로 오버로드되어 총 36개의 메소드가 된다.
* p.534 표
각각의 작업은 세 가지 메소드 형태로 오버로드된다.
- 파리미터화된 URL에 대한 지원 없이 URL 명세로 java.net.URI를 취하는 형태
- 가변적인 인자 목록으로 지정된 URL 파라미터로 String URL 스펙을 취하는 형태
- Map을 지정된 URL 파라미터로 String URL 스펙을 취하는 형태

RestTemplate을 사용하면 코드를 다음과 같이 간결하게 할 수 있다.
```java
public Profile fetchFacebookProfile(String id) {
   RestTemplate rest = new RestTemplate();
   return rest.getForObject("http://graph.facebook.com/{user}", Profile.class, id);
}
```
