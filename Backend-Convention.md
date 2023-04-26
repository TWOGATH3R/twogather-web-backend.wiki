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
