## 1. Convention
### 1. Commit Conevention
- 커밋 내용에 맞게 아래 나열된 커밋 메세지 포맷 중 하나를 골라 사용한다
```
- feat:
- fix:
- refactor:
- docs:
```
### 2. PR convention
- 제목에 커밋 컨벤션과 같이 prefix를 붙여 기능 구현인지 수정인지 명시
```
- feat:
- fix:
- refactor:
- docs:
```
### 3. Branch Strategy
- `issue`생성 후 develop 브랜치에서 issue에 대한 내용 개발 후 pull request 요청을 보내고 팀원에게 코드리뷰를 받는다
### 4. Test Code Covention
- `When`xxx`Then`xxx
- restdocs를 활용하여 api 문서를 작성할땐, mock을 활용하여 controller test를 진행하여 문서를 생성한다


## 2. Tech Stack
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
