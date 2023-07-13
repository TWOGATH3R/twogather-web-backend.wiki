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
- ![image](https://github.com/TWOGATH3R/twogather-web-backend/assets/66842566/7da06048-6e0c-47e1-b7a7-cc0610855c3f)


| 단어 | 설명 |
|-------------|-------------|
| `vuser` | 시간에 따른 동시 사용자 수를 나타냅니다. 이 값이 증가함에 따라 서버에 대한 부하도 증가합니다 |
| `Tests` | 해당 시간에 수행된 테스트 수를 보여줍니다. 사용자 수가 증가함에 따라 테스트 수도 증가합니다. |
| `Errors` | 열은 테스트 중 발생한 에러의 수를 나타냅니다. 모든 행에서 이 값은 0입니다. 즉, 테스트 자체에서는 에러가 발생하지 않았다는 것을 의미합니다. |
| `Mean_Test_Time_(ms)` | 평균 테스트 실행 시간을 밀리초로 보여줍니다. 사용자 수가 증가함에 따라 평균 테스트 시간도 증가하는 것을 볼 수 있습니다. |
| `TPS` | 초당 몇 번의 테스트가 일어났는지를 나타냅니다. 동시 사용자 수가 증가함에 따라 이 값도 증가하는 것으로 보입니다.|

- 오류수가 모든 테스트에서 0으로 유지됩니다. 하지만 잠재적인 성능문제가 존재합니다
- vuser수가 증가함에따라 테스트 시간의 표준 편차도 증가합니다. 이는 응답 시간이 일관되지 않고 많이 달라지므로 사용자 경험이 저하될 수 있음을 의미합니다.
- 또한 TPS가 TPS는 vuser 수에 따라 일관되게 증가하지 않습니다. 
- 이상적으로는 더 많은 사용자를 추가함에 따라 애플리케이션이 적절하게 확장되는 경우 초당 트랜잭션 수가 그에 비례하여 증가해야 합니다. 
- 애플리케이션이 증가된 로드를 효과적으로 처리하는 데 어려움을 겪고 있음을 나타낼 수 없다는 사실을 알 수 있습니다.
- 다음과 같은 방법을 통해 이 문제를 해결할 수 있습니다.
1. [mysql replication](https://github.com/TWOGATH3R/twogather-web-backend/wiki/Mysql-Replication)
2. 서버 여러대로 늘려서 로드밸런싱 ..
3. [쿼리튜닝](https://github.com/TWOGATH3R/twogather-web-backend/wiki/%EC%B5%9C%EC%A0%81%ED%99%94)