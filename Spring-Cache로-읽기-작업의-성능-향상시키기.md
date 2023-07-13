(진행중)
# 배경
- 이전 게시글([성능테스트](https://github.com/TWOGATH3R/twogather-web-backend/wiki/Ngrinder%EB%A5%BC-%EC%9D%B4%EC%9A%A9%ED%95%9C-%EC%84%B1%EB%8A%A5%ED%85%8C%EC%8A%A4%ED%8A%B8))을 참고해주세요
- 특정 동시사용자 수에서 최선의 성능을(빠른응답시간, 적은 에러율) 내보기 위해 이것저것 바꿔가면서 성능을 최적화 해보려고합니다.
- 캐싱을 적용하기에 적합한 API의 특성은 다음과 같습니다
```
- 잦은 변경이 일어나지 않으면서 
- 응답시간이 느릴것으로 예상되는 API
```
- 모든 API에서 부하 테스트를 수행하고 이를 바탕으로 병목현상이 일어나는 API를 선택하기란 현실적으로 어렵기 때문에 위의 특성을 잘 만족시키는 end point를 선택해보려고 하였습니다.
## 적용할 API
```
TopN 가게 불러오기 API
```
- 홈페이지에 처음 들어오면 TOP10가게에 대한 정보를 불러옵니다. 
- 홈페이지의 경우 여러 end point중 높은 트래픽이 예상되며 가게를 불러올때 사용되는 쿼리가 복잡하기 때문에 응답시간도 꽤 걸릴것으로 예상이됩니다.
- 그래서 해당 API에 캐싱을 적용하기로 결정하였습니다
## 기존 성능
- 먼저 nGrinder를 사용하여 TopN 가게 불러오기 API에 대해 성능 테스트를 해봅니다. 
![image](https://github.com/TWOGATH3R/twogather-web-backend/assets/66842566/02ff3662-bab3-4fd0-8207-2caa4a5bc05b)
- 100명으로는 에러율도 적고 테스트 평균 수행시간초 1초이내로 괜찮습니다.
- 200명으로 늘려서 테스트를 진행해보겠습니다.
![image](https://github.com/TWOGATH3R/twogather-web-backend/assets/66842566/d72dd89d-0983-45e9-834b-a0b6e0003a68)
- 에러율은 2만건 중에 1회정도로 적은 반편 수행시간은 1초를 넘어가고 있습니다.
## 캐싱 도입
- [캐싱설정](https://github.com/TWOGATH3R/twogather-web-backend/wiki/%EC%BA%90%EC%8B%B1%EC%84%A4%EC%A0%95)
## 결과
- Postman으로 TOPN개의 가게를 가져오는 기능을 테스트를 해보았습니다.
- 캐싱 적용 후에 응답 시간이 57ms -> 5ms로 변화하였습니다.
- ![image](https://github.com/TWOGATH3R/twogather-web-backend/assets/66842566/bed54843-2f5c-4083-b5e2-f95e5cbfd71d)
- ![image](https://github.com/TWOGATH3R/twogather-web-backend/assets/66842566/95fc3b7c-7baf-456a-8da1-c83023f86eb8)
### 첫요청이 아닌 서너번째의 요청을 가지고 성능 비교를 하는 이유
- 캐싱이란 이전 요청을 기억하는 기능이기 때문에 첫 요청으로는 성능 최적화가 되지 않습니다.
- 그렇기때문에 첫번째 요청이 아닌 요청으로 성능비교를 합니다.
- 또한 첫 번째 요청에는 일반적인 프로세스의 일부가 아닌 일부 추가 작업(ex: 데이터베이스 연결 및 캐시에 데이터 저장)이 포함되는데요.
- 성능 측정은 시스템이 보통의 상태에서 작동할때 계산하는 것이 더 의미가 있습니다. (이러한 값이 일반적인 사용자 경험을 나타내기 때문입니다.)