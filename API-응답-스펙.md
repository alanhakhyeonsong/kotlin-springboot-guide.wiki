어디까지 개인적인 생각일 뿐, 구체적인 네이밍과 전략은 팀 내부에서 결정해서 적용하도록 하자.

백엔드의 API 응답 스펙을 효과적으로 처리하는 방법이 무엇일까? 가장 최선은 API 별로 서로 상이한 응답 포맷으로 던져주지 않는게 좋다.
그렇게 되면, API를 사용하는 프론트의 입장에서도 일관적이지 않아 유지보수가 좋지않다.

경험상 다음과 같은 전략을 사용하곤 했다.
- 성공 응답, 실패 응답 모두를 공통 API 응답 포멧을 통해 던져준다.
- 예외는 가능한 상세하게 처리한다.
- Enum class를 통해 코드값을 정의해둔다.

## API 공통 응답 포맷

```kotlin
package me.ramos.guide.common.response

/**
 * API 공통 응답 class
 *
 * @param T
 * @property returnCode
 * @property returnMessage
 * @property data
 * @constructor Create empty Common response
 */
data class ApiResponse<T>(
    val returnCode: Int,
    val returnMessage: String,
    val data: T? = null) {
}

// 페이지네이션 API 응답의 경우 Response data class가 추가될 수 있음
```

`code`, `message`의 네이밍은 `return`이란 네이밍을 제거하고 맞춰줘도 좋다.
이 내부에 HTTP Status Code값을 프론트 개발자와 규약을 맞춰 넣어주고 message엔 에러 메시지, 성공 메시지를 넣어준다.
중요한건 성공 응답이든, 실패 응답이든 data에 API가 제공해줄 실제 데이터가 담긴다는 것이다.

성공 응답의 케이스를 먼저 보자.

```kotlin
package me.ramos.guide.controller

import me.ramos.guide.common.enum.CodeEnum
import me.ramos.guide.common.response.ApiResponse
import me.ramos.guide.dto.PlayerResponse
import me.ramos.guide.service.PlayerService
import org.springframework.http.ResponseEntity
import org.springframework.web.bind.annotation.GetMapping
import org.springframework.web.bind.annotation.PathVariable
import org.springframework.web.bind.annotation.RequestMapping
import org.springframework.web.bind.annotation.RestController

@RestController
@RequestMapping("/v1/players")
class PlayerController(
    private val playerService: PlayerService
) {

    @GetMapping("/{playerId}")
    fun retrievePlayer(@PathVariable playerId: Long): ResponseEntity<ApiResponse<PlayerResponse>> {
        val result = playerService.findByPlayerId(playerId)
        return ResponseEntity.ok()
            .body(ApiResponse(CodeEnum.OK.code, CodeEnum.OK.message, result))
    }

    @GetMapping
    fun retrieveAllPlayers(): ResponseEntity<ApiResponse<List<PlayerResponse>>> {
        val result = playerService.findAll()
        return ResponseEntity.ok()
            .body(ApiResponse(CodeEnum.OK.code, CodeEnum.OK.message, result))
    }
}
```

Spring MVC를 사용한다면 위와 같이 `ResponseEntity`로 필요한 HTTP Status Code와 body data를 맞춰서 던져주면 좋을 것 같다.

`CodeEnum`을 살펴보자.

```kotlin
package me.ramos.guide.common.enum

import org.springframework.http.HttpStatus

/**
 * HttpResponse 공통 응답 코드
 *
 * @property code HttpStatus code
 * @property message Response Message
 * @constructor Create empty Code enum
 */
enum class CodeEnum(val code: Int, val message: String) {
    // 에러
    BAD_REQUEST(HttpStatus.BAD_REQUEST.value(), "잘못된 요청입니다"),
    PLAYER_NOT_FOUND(HttpStatus.NOT_FOUND.value(), "선수를 찾을 수 없습니다"),
    INTERNAL_SERVER_ERROR(HttpStatus.INTERNAL_SERVER_ERROR.value(), "서버 에러"),
    // 정상 응답
    OK(HttpStatus.OK.value(), "success")
}
```

비즈니스 로직에 맞춰 에러 케이스를 좀 더 상세하게 추가해주면 좋다. 이 정보들을 기반으로 Exception 처리를 할 것이기 때문이다.

`RuntimeException`을 상속받는 전략을 많이 사용한다.

```kotlin
package me.ramos.guide.common.exception

import me.ramos.guide.common.enum.CodeEnum

/**
 * Runtime Exception을 상속받은 공통 에러 포멧
 *
 * @param codeEnum error code, message의 enum
 */
class BaseException(codeEnum: CodeEnum) : RuntimeException(codeEnum.message) {
    val returnCode: Int;
    val returnMessage: String;

    init {
        this.returnCode = codeEnum.code
        this.returnMessage = codeEnum.message
    }
}
```

```kotlin
package me.ramos.guide.common.exception

import me.ramos.guide.common.enum.CodeEnum
import me.ramos.guide.common.response.ApiResponse
import me.ramos.guide.common.util.Logger.Companion.log
import org.springframework.http.HttpStatus
import org.springframework.http.ResponseEntity
import org.springframework.web.bind.annotation.ExceptionHandler
import org.springframework.web.bind.annotation.RestControllerAdvice

@RestControllerAdvice
class ExceptionHandlers {

    // RuntimeException을 상속한 공통 예외인 BaseException에 대한 예외 핸들러
    @ExceptionHandler(BaseException::class)
    fun handleCustomException(e: BaseException): ResponseEntity<ApiResponse<Nothing>> {
        // TODO: log format 정의할 것
        log.error { "message: ${e.returnMessage}, code: ${e.returnCode}"}
        return ResponseEntity.status(HttpStatus.BAD_REQUEST)
            .body(ApiResponse(e.returnCode, e.returnMessage))
    }

    // 비즈니스 로직에 따라 좀 더 구체적인 Exception class와 HTTP Status Code를 다양하게 잡는다면 handler를 추가해준다.
    // Request DTO의 Validation 처리도 마찬가지로 그에 맞게 던져주자.

    @ExceptionHandler(Exception::class)
    fun handleException(e: Exception): ResponseEntity<ApiResponse<Nothing>> {
        // TODO: log format 정의할 것
        log.error { "message: ${e.message}, code: ${HttpStatus.INTERNAL_SERVER_ERROR.value()}"}
        return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
            .body(ApiResponse(CodeEnum.INTERNAL_SERVER_ERROR.code, CodeEnum.INTERNAL_SERVER_ERROR.message))
    }
}
```

결과적으로 성공/실패 케이스의 응답 포멧은 아래와 같이 일관적인 형태로 나타나게된다. `ResponseEntity`에 반드시 `status`를 명시해서 처리해주자.
에러케이스인데 HTTP 200 OK로 떨어지는 불상사를 방지하기 위해...

```json
// 성공
{
  "resultCode": 200,
  "resultMessage": "success",
  "data": {
    "name": "Vini Jr",
    "backNumber": 7,
    "nationality": "Brazil",
    "teamName": "Real Madrid CF",
    "league": "La Liga"
  }
}

// 실패
{
  "returnCode": 404,
  "message": "선수를 찾을 수 없습니다",
  "data": null
}

{
  "returnCode": 500,
  "message": "서버 에러",
  "data": null
}
```