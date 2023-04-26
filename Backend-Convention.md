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
- `issue`생성 후 develop 브랜치에서 issue에 대한 내용 개발 후 pull request 요청을 보내고 팀원에게 코드리뷰를 받는다
### 4. Test Code Covention
- `When`xxx`Then`xxx
- restdocs를 활용하여 api 문서를 작성할땐, mock을 활용하여 controller test를 진행하여 문서를 생성한다
### 5. Exception Convention

- 도메인별로 Exception class를 정의하고, enum을 사용하여 error code와 message를 작성한다.
- domain별로 error를 구분하여 볼 수 있다
- Exception의 구성이 단순해진다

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

### Dto Convention

- 기본적으로 save, update시의 형식이 통일되어있기때문에 `xxx`Response, `xxx`Request 이런식으로 Dto의 이름을 정한다
- 또한 Response의 경우 항상 상위클래스로 감싸서 data안에 객체를 넣어주는 다음과 같은 형태로 보낸다
```java
    @AllArgsConstructor
    @NoArgsConstructor
    @Getter
    private static class Response {
        private BusinessHourResponse data;
    }
```

## 2. Tech Stack
[기술 스택 선정 과정](https://github.com/Flre-fly/twogather-web-backend/wiki/%EC%95%84%ED%82%A4%ED%85%8D%EC%B3%90-%EC%84%A4%EA%B3%84)
### 1. Language
- Java 11

### 2. Framework
- Spring boot
- Spring Data JPA

### 3. Documentation
- Spring REST Docs VS Swagger
- TBD

### 4. Logging
- SLF4J
- logback
