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

만약, Swagger Docs 페이지의 title, description 등의 info 정보를 바꾸고 싶다면 아래와 같이 Configuration을 걸어준다.

```kotlin
package me.ramos.guide.config

import io.swagger.v3.oas.models.Components
import io.swagger.v3.oas.models.OpenAPI
import io.swagger.v3.oas.models.info.Info
import org.springframework.context.annotation.Bean
import org.springframework.context.annotation.Configuration

@Configuration
class OpenApiConfig {

    @Bean
    fun openApi(): OpenAPI {
        return OpenAPI()
            .components(Components())
            .info(apiInfo())
    }

    private fun apiInfo(): Info {
        return Info()
            .title("Guide for Spring Boot with Kotlin API Docs")
            .description("Ramos의 Open API 3 Test")
            .version("v1.0.0")
    }
}
```

![image](https://github.com/alanhakhyeonsong/kotlin-springboot-guide/assets/60968342/cc126f84-fc81-4540-88f7-8f6ccf7f3e34)

API Docs 적용 예시는 다음과 같다.
![image](https://github.com/alanhakhyeonsong/kotlin-springboot-guide/assets/60968342/a2a47997-a846-4290-903b-5e6a87b4d1fc)
