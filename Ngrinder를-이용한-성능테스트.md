# 배경
- 자바 테스트 코드를 통해 코드의 안정성을 보장할 순 있지만 다음과 같은 사항은 알 수 없었습니다.
1. 어느 정도의 부하 를 견딜 수 있는가?
2. 시스템(데이터베이스, 서버), 자원(cpu, disk, memory 등)에서 병목 이 생기진 않는가?
3. 자원을 효율적 으로 사용하는가?
4. 메모리 누수, 오류, 오버플로우 는 발생하지 않는가?
5. 장애 조치와 복구 가 잘 동작을 하는가?
- 프로젝트가 실제로 서비스 된다는 가정하에 성능테스트를 해보고, 위와 같은 사항에 대해서 대비책을 마련하고 싶었습니다.
- 그 과정에서 도구들 중 무료이고, 자료가 많은 Ngrinder를 사용하게 되었습니다.

## 성능 테스트를 위한 개념
### 서버 성능 테스트의 종류
- 부하 테스트 (Load Test)
    - 시스템이 한계에 도달할때까지 점진적으로 부하를 증가시켜 시스템을 테스트하는 것
- 스트레스 테스트 (Stress Test)
    - 시스템이 과부하 상태에서 어떻게 작동하는지를 파악하는 테스트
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
- 가장 높은 부하와 함게 테스트를 돌려보았습니다.
![image](https://github.com/TWOGATH3R/twogather-web-backend/assets/66842566/bde22cb6-fded-4373-97e8-ac6faebfb9f2)
- too low TPS 라는 문구와 함께 테스트가 종료되었습니다.
### 테스트 결과 분석
- 서버 구성: t2.micro
- CPU: vCPU 1개
- 메모리: 1GB
- EBS 전용 스토리지(로컬 SSD 스토리지 없음)
- MTT(=Mean Test Time)는 테스트의 평균적인 1회 수행 시간을 의미합니다
![image](https://github.com/TWOGATH3R/twogather-web-backend/assets/66842566/4733a274-058c-479a-9d44-c8b73de6cec9)
- 실 서비스에서는 응답시간을 최소 1초 이하로 줄여야하는데 6-7초 정도가 걸리고 있습니다