# 배경
- 학부생때의 첫 프로젝트에서 Exception 관리를 따로 하지 않고, 필요한 예외가 생기면 Exception class를 추가로 만들어서 사용했었습니다. 
- 이렇게 사용하니 비슷한 예외를 다른 이름으로 만들게 되기도하고, 해당 Exception class가 언제 사용될지 예측할 수 없다는 단점이 있었습니다.
- 그래서 도메인별로 Exception class를 정의하고, enum을 사용하여 error code와 message를 작성하였습니다. 그럼 다음과 같은 장점이 있습니다.
    - domain별로 error를 구분하여 볼 수 있다
    - Exception의 구성이 단순해진다
    - 에러처리를 위한 표준화 된 방식을 제공하여 코드의 문제를 디버깅하는데 쉬워지고, 오류별로 class를 만드는 방식보다 기존오류를 수정하기도 쉬워진다
    - 협업이 쉬워진다. domain별로 error분류를 해놓았기때문에 더 직관적이다. 그렇기때문에 커뮤니케이션하기가 더 쉬워진다
    - 코드 가독성이 좋아졌다
- 하나의 Exception을 상속받아야 ControllerAdvice에서 공통처리가 가능합니다. 
- 그렇기 때문에 ClientException이라는 부모 클래스를 만들고, 이를 상속받아 구현하는 방식으로 Exception class들을 구현하였습니다.

```java
public class CommentException extends ClientException{
    public enum CommentErrorCode {
        NO_SUCH_COMMENT("해당하는 대댓글이 존재하지않습니다"),
        MAX_1_COMMENT("최대 1개의 대댓글만 작성할 수 있습니다");
        private final String message;

        CommentErrorCode(String message) {
            this.message = message;
        }
        public String getMessage(){ return message; }
    }
    private final CommentErrorCode errorCode;

    public CommentException(CommentErrorCode errorCode){
        super(errorCode.getMessage());
        this.errorCode = errorCode;

    }
    public CommentErrorCode getErrorCode(){
        return errorCode;
    }
}
```
- 하지만 이 Exception class에도 문제가 있었는데, 도메인 별로 Http Status가 다를 수 있음을 놓친 점이었습니다.
- 기존 코드를 모두 변경하는것은 어려운 작업이었기 때문에 인자를 하나받는 생성자(http status가 bad request)외의 추가로 status를 같이 받는 생성자를 추가해주었습니다. 
- 그 결과 status와 errorcode를 직접정의할 수 있게 되어 문제가 해결되었습니다.
```java
public class CommentException extends ClientException{
    public enum CommentErrorCode {
        NO_SUCH_COMMENT("해당하는 대댓글이 존재하지않습니다", HttpStatus.NOT_FOUND),
        MAX_1_COMMENT("최대 1개의 대댓글만 작성할 수 있습니다");
        private final String message;
        private final HttpStatus status;

        CommentErrorCode(String message) {
            this.message = message;
            this.status = HttpStatus.BAD_REQUEST;
        }
        CommentErrorCode(String message, HttpStatus status) {
            this.message = message;
            this.status = status;
        }
        public String getMessage(){ return message; }
        public HttpStatus getStatus(){ return status; }
    }
    private final CommentErrorCode errorCode;

    public CommentException(CommentErrorCode errorCode){
        super(errorCode.getMessage());
        this.errorCode = errorCode;

    }
    public HttpStatus getStatus() {return errorCode.status;}
    public CommentErrorCode getErrorCode(){
        return errorCode;
    }
}
```