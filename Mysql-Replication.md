# 배경
- [서버 성능 테스트](https://github.com/TWOGATH3R/twogather-web-backend/wiki/Ngrinder%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EC%84%B1%EB%8A%A5%ED%85%8C%EC%8A%A4%ED%8A%B8)
- 현재 진행중인 프로젝트는 데이터베이스 서버가 한대로 데이터베이스에 장애가 발생한 경우 운영중인 서비스에 큰 타격을 줄 것입니다. 데이터의 가용성을 보장하는데 mysql replication은 도움을 줍니다.
- 읽기 요청을 분산시켜서 시스템의 전반적인 응답속도를 향상시킬 수 있습니다.