## 1. Convention
### 1. Commit Conevention
- [udacity의 커밋 컨벤션 가이드](https://doublesprogramming.tistory.com/256)를 따름
```
type: subject
body
footer
```
- **type**
    - 커밋 내용에 맞게 아래 나열된 커밋 메세지 포맷 중 하나를 골라 사용
```
- feat: (새로운 기능 추가)
- fix: (버그 수정)
- refactor: (코드 리팩토링)
- test: (테스트 코드 수정 및 추가. 제품 코드에 영향을 미치지 않는 경우)
- docs: (README 등 문서 수정)
```
- **subject**
    - 커밋 제목에 해당
    - 예) docs: README 로컬 실행 방법 추가
- **body**
    - 커밋에 대한 상세한 설명이 필요할 경우 간략하게 작성
- **footer**
    - issue tracker id를 작성할 때 사용
    - 예) Resolves: #123, See also: #456, #789
### 2. PR convention
- 제목에 커밋 컨벤션과 같이 `prefix`를 붙여 기능 구현인지 수정인지 명시
- PR시 코드의 의도를 요약하고 리뷰어가 원하는 피드백의 방향을 알 수 있도록 함
### 3. Branch Strategy
- 브랜치 전략을 사용하면 서로 다른 브랜치에서 동시에 작업할 수 있다 그래서 쉽게 협업할 수 있다
- 하나의 브랜치에서만 작업하게 되면, 하나의 기능을 작업하는 도중에는 해당 브랜치가 불완전한 상태로 존재할 것이다
- 기획변경으로 해당 기능이 필요없어 졌을때 롤백이어려워진다
- 그렇기때문에 개발하는 브랜치를 두고, 그 하위에 기능별로 브랜치를 만들어서 기능 완성 후 병합하는 식으로 가야한다
- 브랜치 전략에는 `Github Flow`, `Git Flow` 가 있다.
- `Git Flow`는 다소 복잡하다. 여러 브랜치를 나누는것이 좋을 수도있지만, 개발자의 실수를 유발하기도 한다.
- 웹 애플리케이션은 보통 여러버전이 필요하기보단, 최신버전 하나가 필요하다. 때문에 `Git Flow`보다 단순한 `Github Flow`를 주로 사용한다
- 새로운기능을 개발하는 topic 브랜치, 언제배포하든 상관이 없는 커밋만 남겨진 main브랜치로 이루어져있다. 
- 버그 수정을 하더라도 topic에서 작업한 후 배포완료시점이 되면 main브랜치로 병합한다.

### 4. Test Code Covention
- Controller의 경우 mock을 활용한 docs 작성에 초점을 둔 단위테스트 진행
- Service, Repository의 경우 단위테스트를 매번 진행한다. 당장은 코드가 단순하더라도 나중에 기능이 추가되고 복잡화 되면서 단위테스트의 중요성이 커질것임
- test의 종류에는 단위/통합/인수 테스트가 있고, 서로는 서로를 대체할 수 없기에 모두를 작성해야한다. 즉, a라는 기능이 추가됐을때 다음과 같이 여섯가지에 대한 테스트를 모두 작성해야함
    1. a기능의 controller단위테스트
    2. a기능의 service단위테스트
    3. a기능의 repository단위테스트
    4. a기능의 controller <-> service통합테스트
    5. a기능의 service <-> repository통합테스트
    6. 인수테스트
- 모든 기능에 대해 이 일을 수행하는것은 매우 번거롭기도하고, 그만큼의 중요성도 잘 모르겠다. 그래서 일단은 단순한 기능에 대해서는 단위테스트만을 수행하고, 복잡하고 중요하기에 테스트가 필요한 부분에 대해서 통합테스트와 인수테스트를 추가로 수행하려고한다

- 테스트 메서드 명은 다음과 같이 통일한다
    - `Whenxxx`, `Thenxxx` 
- 상수의 경우 상수class에서 작업한 뒤, 해당 class를 import하는 방식으로 사용한다
- test method명은 영어(카멜케이스)로 작성하되, displayName과 같은 경우 한글로 작성해도 된다
- restdocs를 활용하여 api 문서를 작성할땐, mock을 활용하여 controller test를 진행하여 문서를 생성한다
    - 각 request, response의 멤버들의 "필드명, type, description, 필수값여부, 형식"에 대한 정보를 포함해야한다 

### 5. Exception Convention
- 도메인별로 Exception class를 정의하고, enum을 사용하여 error code와 message를 작성한다.
    - domain별로 error를 구분하여 볼 수 있다
    - Exception의 구성이 단순해진다
    - 에러처리를 위한 표준화 된 방식을 제공하여 코드의 문제를 디버깅하는데 쉬워지고, 오류별로 class를 만드는 방식보다 기존오류를 수정하기도 쉬워진다
    - 협업이 쉬워진다. domain별로 error분류를 해놓았기때문에 더 직관적이다. 그렇기때문에 커뮤니케이션하기가 더 쉬워진다
    - 코드 가독성이 좋아졌다
- clientException은 하나의 메서드에서 공통처리할것이기때문에 클라이언트 오류를 표현하는 ClientException을 만들고, 이 exception을 상속받는 식으로 구현한다
그리고 exception에는 status를 두고 다음과 같이 생성자를 두개 정의한다
- status, errorcode를 받는 생성자 -> status, errorcode직접정의가능
- errorcode만 받는 생성자 -> status가 Bad_Request로 설정됨
- 대부분의 error code가 bad request이고, 코드를 리팩토링하는과정에서 이전코드에 영향을 최소화하기위해 이 방법을 택하였다

- 예시
```java
package com.twogather.twogatherwebbackend.exception;

import org.springframework.http.HttpStatus;

public class StoreException extends ClientException{

    public enum StoreErrorCode {
        DUPLICATE_NAME("이름이 중복됩니다"),
        STORE_NOT_FOUND("해당하는 가게가 존재하지 않습니다");

        private final String message;

        StoreErrorCode(String message) {
            this.message = message;
        }
        public String getMessage(){ return message; }
    }
    private final HttpStatus status;
    private final StoreErrorCode errorCode;
    public StoreException(StoreErrorCode errorCode, HttpStatus status){
        super(errorCode.getMessage());
        this.errorCode = errorCode;
        this.status = status;
    }
    public StoreException(StoreErrorCode errorCode){
        super(errorCode.getMessage());
        this.errorCode = errorCode;
        this.status = HttpStatus.BAD_REQUEST;
    }
    public HttpStatus getStatus() {return status;}
    public StoreErrorCode getErrorCode(){
        return errorCode;
    }
}

```
### 6. Error Convention
- error Handler를 도메인별로 정의하고, 해당 exception이 터지면 적절한 error code와 함께 error Response를 응답값으로 보낸다
- error response와 일반 response를 구분한 이유는, 응답이 성공했을때와 실패했을때를 명확히 구분하기 위함

### 7. Dto Convention
- (기본적으로 save, update시의 형식이 통일되어있기때문에) 다음과 같이 Dto의 이름을 정한다
- `xxxResponse`, `xxxRequest`
- 캐싱기능을 활용할지 미정이다. 캐싱기능을 활용할 경우 모든 객체에 timestamp를 넣어주는것이 캐싱기능의 확인에 도움이 되고, 추가정보를 제공함으로써 성능분석 등 여러 상황에서 활용할 수 있다.
- 그렇기때문에 Response의 경우 항상 상위클래스로 감싸서 data안에 객체를 넣어주는 다음과 같은 형태로 보낸다
- 항상 Response를 매 클래스에서 정의하기 번거롭기때문에 제네릭을 활용하여 Response객체를 정의하도록 한다
```java
    @AllArgsConstructor
    @NoArgsConstructor
    @Getter
    private static class Response {
        private BusinessHourResponse data;
    }
```
### 8. Issue Convention
아래 형식으로 작성
```
* 개발type
- [ ] 해야할 목록
```
---
* feat
- [x]  해당 api 요청은 어떠한 권한이 필요하지 않는다.
- [x]  처음 온 사용자는 consumer과 storeOwner중에 선택하여 회원가입을 할 수 있다
- [x]  storeOwner가 입력한 사업자 등록번호가 진짜인지 확인하는 과정이 필요하다
* test
- [ ] 회원이 들어왔을때 회원가입이 성공적으로 잘 되는지 test
- [ ] 회원이 잘못된id/pw로 서버에 요청을 보냈을때 error message 를 제대로 잘 보내는지 test
- [ ] 로그인 시 authentication이 제대로 권한정보를 가지고 있는지 test
- [ ] 특정 자격이 없는 유저가 특정 자격을 필요로하는 곳에 요청보냈을때 거부 test

## 2. Tech Stack
[Architecture](https://github.com/Flre-fly/twogather-web-backend/wiki/%EC%95%84%ED%82%A4%ED%85%8D%EC%B3%90-%EC%84%A4%EA%B3%84)
### 1. Language
- Java 11

### 2. Framework
- Spring boot
- Spring Data JPA

### 3. Documentation
- Spring REST Docs VS Swagger
- TBD

### 4. Logging
- logback(SLF4J)

### 5. 쿼리 작성 라이브러리
- Query DSL

### 6. Test
- Junit
- Mock

