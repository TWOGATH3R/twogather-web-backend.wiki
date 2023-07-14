# 배경
- [서버 응답 대기 문제 해결](https://github.com/TWOGATH3R/twogather-web-backend/wiki/%EC%84%9C%EB%B2%84-%EC%9D%91%EB%8B%B5-%EC%97%86%EB%8A%94-%ED%98%84%EC%83%81-%ED%95%B4%EA%B2%B0%ED%95%98%EA%B8%B0)
- 위의 과정을 수행하던중, 높은 트래픽이 올때면 nginx의 cpu점유율이 70%을 넘는 것을 알게되었습니다.
![image](https://github.com/TWOGATH3R/twogather-web-backend/assets/66842566/b2dfb70f-8015-4cf8-b474-260595c77671)
- (nginx는 https 연결을 위해 인스턴스에 설치해둔 것입니다)
- nginx의 설정파일의 유효성을 확인해보고 nginx의 error 로그를 확인해서 cpu와 관련된 로그들이 없음을 확인하였습니다.
- 이 문제를 해결하기 위해서 로드밸런싱을 도입해보려고 합니다.

## 로드밸런싱
