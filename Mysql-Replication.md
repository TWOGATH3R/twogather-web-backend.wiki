# 배경
- [서버 성능 테스트](https://github.com/TWOGATH3R/twogather-web-backend/wiki/Ngrinder%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EC%84%B1%EB%8A%A5%ED%85%8C%EC%8A%A4%ED%8A%B8)
- 서버 성능 테스트의 결과를 바탕으로 최대한의 성능을 보장하기 위해 이번엔 Mysql Replication을 진행해보고자 합니다.
## DB Replication
- 두 개 이상의 Master/Slave DBMS을 이용하여 DB의 부하를 분산 시키는 기술 입니다
- Replication은 다음과 같은 장점을 가지고 있습니다.
   - 고가용성: 마스터 DB에 장애가 발생하더라도 slave 디비중 하나를 승격시켜 고가용성을 제공할 수 있습니다.
   - 요청분산에 따른 성능향상: 읽기 요청을 분산시켜 시스템의 전반적인 응답속도를 향상시킬 수 있습니다.
- 이번 게시글에선 두번째 특징을 활용하여 성능향상을 목표로 진행해보겠습니다.
- 