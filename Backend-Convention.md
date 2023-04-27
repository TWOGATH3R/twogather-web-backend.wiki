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

- 예시
```java
public class BusinessHourException extends RuntimeException{
    public enum BusinessHourErrorCode {
        NO_SUCH_BUSINESS_HOUR_BY_STORE_ID("해당 가게의 영업시간 정보가 없습니다"),
        NO_SUCH_BUSINESS_HOUR_BY_BUSINESS_HOUR_ID("해당 영업시간 정보는 존재하지 않습니다"),
        DUPLICATE_DAY_OF_WEEK("이미 해당 요일에 대한 영업 시간이 등록되어 있습니다"),
        INVALID_TIME("시간정보가 유효하지 않습니다.");
        private final String message;

        BusinessHourErrorCode(String message) {
            this.message = message;
        }
        public String getMessage(){ return message; }
    }
    private final BusinessHourErrorCode errorCode;

    public BusinessHourException(BusinessHourErrorCode errorCode){
        super(errorCode.getMessage());
        this.errorCode = errorCode;
    }
    public BusinessHourErrorCode getErrorCode(){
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

