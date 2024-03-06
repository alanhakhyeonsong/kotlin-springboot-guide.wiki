## Open API 3
[OpenAPI 3 Library for Spring Boot](https://springdoc.org/#getting-started)

Swagger를 사용할 경우 Controller 코드에 `@Operation` 등의 애노테이션을 지저분하게 추가해야 한다는 점이 단점이다.
Spring REST Docs를 사용하면 테스트 코드가 장황해지는 것도 문제다.

프로덕트 코드나 테스트 코드에 불필요한 것들을 제거하고 외부 정적 파일(yaml 파일)로 API Spec을 정의할 수 있다면 고려해볼만 하다.

### 설정
의존성을 다음과 같이 추가한다.

```kotlin
dependencies {
    // Open API 3
    implementation("org.springdoc:springdoc-openapi-starter-webmvc-ui:2.3.0")
}
```

```yaml
// application.yaml
springdoc:
  swagger-ui:
    path: /api-docs
    urls:
      - url: /openapi/api.yaml
        name: Player API
  api-docs:
    groups:
      enabled: true
  cache:
    disabled: true
```

Controller API 마다 경로를 다르게 가져갈 수 있지만 예시 설정은 위와 같이 하나의 url만 지정하였다.

yaml 형식은 아래에서 참고한다.
- [OpenAPI Specification](https://spec.openapis.org/oas/v3.0.3)
- [OpenAPI 란? (feat. Swagger)](https://gruuuuu.github.io/programming/openapi/)

실 적용 코드는 아래 링크에서 확인해보자.
https://github.com/alanhakhyeonsong/kotlin-springboot-guide/tree/main/src/main/resources/static