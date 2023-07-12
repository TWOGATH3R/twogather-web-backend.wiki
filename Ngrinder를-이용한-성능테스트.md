# 배경
- 자바 테스트 코드를 통해 코드의 안정성을 보장할 순 있지만 실제 사용자가 늘어남에 따라 어느정도의 부하를 견딜 수 있을지에 대한 테스트는 할 수 없었습니다.
- 실제상황을 시뮬레이션 해서 어느정도 요청을 견딜 수 있는지를 확인하는 과정이 필요하다고 생각하였고, 
- 안정적인 서비스 제공 더불어 성능 최적화를 통한 사용자의 긍정적인 경험을 이끌어내는 것이 중요하다 생각하였습니다.
- 그 과정에서 도구들 중 무료이고, 자료가 많은 Ngrinder를 사용하게 되었습니다.

## 성능 테스트를 위한 개념
### 사용되는 단어
- Users: 서버를 사용중인 사람
    - Concurrent User: 웹 페이지를 띄어놓은 사용자처럼, **언제든지 부하를 줄 수 있는 사용자.**
    - Active User: 메뉴를 누르고 결과가 나오기를 기다리는 등 **실제로 서버에 부하**를 주고 있는 사용자.
- TPS
    - **Transaction per second**는 성능 테스팅의 주요 지표
    - **일정 시간동안 얼마나 많은 요청을 처리할수 있는지**를 나타낸다.
- Time
    - 서비스 사용중의 시간을 의미한다. 
### 좋은 서버 성능이란?
- 사용자관점: 빠른 Response Time
- 개발자관점: 서버가 원하는 만큼의 사용자를 감당 가능

## nGrinder를 사용한 성능 테스트 과정(윈도우, 자바8 기준)
1. nGrinder war 파일 다운
- [링크](https://github.com/naver/ngrinder/releases)
2. 1번에서 다운받은 war 파일이 있는 위치에서 아래 명령어 실행
- 버전은 자신의 버전에 맞게 바꿔줍니다
- 8300포트로 admin web이 서비스됩니다
```
java -jar ngrinder-controller-3.5.3.war --port=8300
```
3. localhost:8300 주소로 들어갑니다
- [localhost:8300](http://localhost:8300/)
- 최초 접속 정보는 ID: admin, Password: admin입니다.
4. 부하 스크립트 작성
- nGrinder Admin Web > Script > "+Create" > Create a script 클릭합니다.
5. 에이전트 다운로드 및 실행
- nGrinder Admin Web > admin > Download Agent 클릭하여 에이전트 파일을 다운로드합니다.
- 다운로드 후 해당 폴더에 가서 아래 명령어를 수행합니다
- 버전은 자신의 버전으로 바꿉니다
- 윈도우의 경우 bat파일을 실행시킵니다
```
$ tar -xvf ngrinder-agent-3.5.3-localhost.tar
$ cd ngrinder-agent​
$ run_agent.bat
```
6. agent 접속 확인
- 정상적으로 agent가 controller에 접속이된다면 agent management에 다음과 같은 agent 접속을 확인
- ![image](https://github.com/TWOGATH3R/twogather-web-backend/assets/66842566/db40093d-18cd-49e6-95ef-abcf1ede2b82)
7. 부하 테스트 작성 및 실행
- nGrinder 홈화면에서 테스트하고자 하는 도메인과 스크립트 타입(Groovy)을 선택합니다
- vuser: 동시에 접속하는 사용자 수 
- vuser = agent x process x thread 
- Agent: Agent수, Controller에 연결승인된 수만큼까지만 지정할 수 있다.
- Vuser per agent: Agent당 가상 유저수, Process와 Thread로 구성한다.
- Script: 테스트할 스크립트
- Target Host: 테스트 대상 호스트
- Duration: 테스트할 시간
- Run Count: 테스트 실행 횟수(각 Thread당으로 전체 실행 횟수는 Vuser per agent를 곱한 값이다)
- Enable Ramp-Up: 트래픽을 서서히 증가하게하는 설정
## 부하테스트 과정
```
- 서버 구성: t2.micro
- CPU: vCPU 1개
- 메모리: 1GB
- EBS 전용 스토리지(로컬 SSD 스토리지 없음)
```
- MTT(=Mean Test Time)는 테스트의 평균적인 1회 수행 시간을 의미합니다
- 프로젝트가 실제 운영이 되고 있다면 사용자 수를 분석하여 vuser의 적정값을 연구해봤겠지만 
- 아직 실 사용자가 없는 저희 프로젝트에서는 <U>적정한 vuser값</U>을 찾기가 힘들었습니다.
- 그래서 적정한 vuser값을 특정한 뒤, 로드밸런싱 등의 방법으로 <U>가지고 있는 자원에서 최대한의 성능</U>을 내보려고 하였습니다.
- 트래픽이 많을것으로 예상되고 중요한 API중 하나인 <U>로그인 API</U>를 대상으로 성능테스트를 진행하였습니다.
- ![image](https://github.com/TWOGATH3R/twogather-web-backend/assets/66842566/d0329f6c-a229-47b7-a888-ee7a74a95148)

| 단어 | 설명 |
|-------------|-------------|
| `vuser` | 시간에 따른 동시 사용자 수를 나타냅니다. 이 값이 증가함에 따라 서버에 대한 부하도 증가합니다 |
| `Tests` | 해당 시간에 수행된 테스트 수를 보여줍니다. 사용자 수가 증가함에 따라 테스트 수도 증가합니다. |
| `Errors` | 열은 테스트 중 발생한 에러의 수를 나타냅니다. 모든 행에서 이 값은 0입니다. 즉, 테스트 자체에서는 에러가 발생하지 않았다는 것을 의미합니다. |
| `Mean_Test_Time_(ms)` | 평균 테스트 실행 시간을 밀리초로 보여줍니다. 사용자 수가 증가함에 따라 평균 테스트 시간도 증가하는 것을 볼 수 있습니다. |
| `TPS` | 초당 몇 번의 테스트가 일어났는지를 나타냅니다. 동시 사용자 수가 증가함에 따라 이 값도 증가하는 것으로 보입니다.|

- "vuser" 값이 400을 넘어서면서 "Tests"의 수가 감소하고, 이후에는 0이 되는 것을 볼 수 있습니다. 
- 이는 서버가 과부하 상태로 진입하여 더 이상 요청을 처리하지 못하게 된 것으로 보입니다.
- 따라서 이 테스트 결과는 서버의 한계가 동시에 <U>약 400명의 사용자를 수용</U>하는 것으로 보이며, 
- 이를 넘어서는 경우 서버가 다운되는 것으로 보입니다. 
- 향후 프로젝트의 규모가 커지고 사용자가 증가할 것을 대비하여 <U>서버의 성능을 자체를 향상</U>시키거나, <U>로드 밸런서</U>를 사용하여 여러 서버에 <U>부하를 분산</U>시키는 등의 대책이 필요해 보입니다.
- 서버의 성능 자체를 향상시키기엔 aws 프리티어의 한도가 존재하지에 성능을 향상시킬 순 없었습니다.
- 여러 계정을 사용하는 방식으로 서버를 늘릴 순 있다고 판단이 되어 다음 방법들을 적용해 볼 예정입니다.
1. [스프링 캐시 사용해서 읽기 성능 향상시키기](https://github.com/TWOGATH3R/twogather-web-backend/wiki/Spring-Cache%EB%A1%9C-%EC%9D%BD%EA%B8%B0-%EC%9E%91%EC%97%85%EC%9D%98-%EC%84%B1%EB%8A%A5-%ED%96%A5%EC%83%81%EC%8B%9C%ED%82%A4%EA%B8%B0)
2. [mysql replication](https://github.com/TWOGATH3R/twogather-web-backend/wiki/Mysql-Replication)
3. 서버 여러대로 늘려서 로드밸런싱 ..
4. [쿼리튜닝](https://github.com/TWOGATH3R/twogather-web-backend/wiki/%EC%B5%9C%EC%A0%81%ED%99%94)