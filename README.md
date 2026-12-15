# SpringWebMvcLab

[Spring Web MVC 공식 문서](https://docs.spring.io/spring-framework/reference/web/webmvc.html)를 장별로 읽으면서, **주제마다 따로 실행되는 예제 103개**를 만든 실습 모음입니다.
DispatcherServlet 구조부터 애노테이션 컨트롤러, MVC 설정, 뷰 기술, WebSocket · STOMP까지 문서 순서대로 따라갑니다.

![Java](https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5-6DB33F?logo=springboot&logoColor=white)
![Spring Web MVC](https://img.shields.io/badge/Spring%20Web%20MVC-6DB33F?logo=spring&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket%20%C2%B7%20STOMP-010101)
![Maven](https://img.shields.io/badge/Maven-C71A36?logo=apachemaven&logoColor=white)

> 2026년 6월에 만들었습니다. 예제마다 `MainApplication`이 따로 있고, 그 파일 주석에 확인용 `curl` 명령과 기대 응답을 적어 두었습니다.

<br>

## 목차

- [한눈에 보기](#한눈에-보기)
- [장별 예제](#장별-예제)
- [실행 방법](#실행-방법)

<br>

## 한눈에 보기

<p align="center">
  <img src="docs/images/overview.png" alt="장별 예제 지도: DispatcherServlet 12 · 애노테이션 컨트롤러 26 · MVC 설정 15 · 뷰 기술 11 · WebSocket 26 · 그 밖의 장 13" width="100%">
</p>

<br>

## 장별 예제

패키지는 모두 `com.ysy.webmvc` 아래에 있고, 문서의 장 이름을 그대로 따랐습니다.

| 패키지 | 문서 장 | 예제 수 | 다룬 내용 |
|---|---|:---:|---|
| `dispatcherservlet` | DispatcherServlet | 12 | 컨텍스트 계층, 특수 빈 타입, 요청 처리 순서, 인터셉터, 예외 처리, 뷰 리졸버, 로케일, 멀티파트, 로깅, 경로 매칭 |
| `annotatedcontrollers` | Annotated Controllers | 26 | 요청 매핑, 핸들러 메서드 인자와 반환 타입 19가지, `@ModelAttribute`, `@InitBinder`, 검증, 예외 처리, `@ControllerAdvice` |
| `functional` | Functional Endpoints | 1 | `RouterFunction` · `HandlerFunction` |
| `urilinks` | URI Links | 1 | `UriComponentsBuilder` · `MvcUriComponentsBuilder`로 링크 만들기 |
| `async` | Asynchronous Requests | 1 | `Callable` · `DeferredResult` · `SseEmitter` · `StreamingResponseBody` |
| `cors` | CORS | 1 | `@CrossOrigin` · `CorsRegistry` |
| `versioning` | API Versioning | 1 | 요청마다 API 버전 지정 |
| `errorresponses` | Error Responses | 1 | `ErrorResponse` · `ProblemDetail` |
| `caching` | HTTP Caching | 1 | `CacheControl` · ETag · Last-Modified |
| `rangerequests` | Range Requests | 1 | `Range` 헤더로 일부만 응답 |
| `databinding` | Data Binding | 1 | `DataBinder` · `@InitBinder` |
| `viewtech` | View Technologies | 11 | Thymeleaf, FreeMarker, Groovy Markup, JSP, HTML 조각, Script Views, PDF · Excel, RSS · Atom, Jackson, XML 마샬링, XSLT |
| `mvcconfig` | MVC Config | 15 | 형 변환, 검증, 인터셉터, 콘텐츠 타입, 메시지 컨버터, 뷰 컨트롤러 · 리졸버, 정적 자원, 기본 서블릿, 경로 매칭, API 버전, Java · XML 고급 설정 |
| `http2` | HTTP/2 | 1 | `server.http2` 설정 |
| `restclients` | REST Clients | 1 | `RestClient` · `RestTemplate` · `WebClient` |
| `testing` | Testing | 1 | `@WebMvcTest` · `MockMvc` |
| `security` | Security | 1 | `SecurityFilterChain` |
| `websocket` | WebSockets | 26 | WebSocket API, SockJS 대체 전송, STOMP 23가지(브로커, 사용자 목적지, 메시지 순서, 인증 · 인가, 인터셉터, 모니터링, 성능, STOMP 클라이언트, 테스트 등) |

<br>

## 실행 방법

JDK 17 이상과 Maven이 필요합니다. 실행할 예제의 `MainApplication`을 골라 띄운 뒤, 그 파일 주석에 적힌 `curl`로 확인합니다.

```bash
# 예: Controller Advice 예제
mvn spring-boot:run -Dspring-boot.run.main-class=com.ysy.webmvc.annotatedcontrollers.controlleradvice.MainApplication

curl -i http://localhost:8080/boom
# → 500 "global: IllegalArgumentException oops"
```

IDE에서 각 `MainApplication`의 `main`을 바로 실행해도 됩니다.
