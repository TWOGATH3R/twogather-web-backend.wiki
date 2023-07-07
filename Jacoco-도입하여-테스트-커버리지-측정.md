# 배경
- 여러 상황을 가정하여 테스트를 작성하였는데 작성한 코드가 어느정도로 커버리지를 갖는지 알 수 없었습니다.
- Jacoco를 활용하여 커버리지를 측정해보았습니다.

## Jacoco 사용
- (gradle 환경)
1. build.gradle 설정 추가
```
plugins {
	id 'jacoco'
}
jacoco {
	toolVersion = '0.8.8'
}
jacocoTestReport {
    reports {
        xml.enabled true
        csv.enabled true
        html.enabled true

        xml.destination file("${buildDir}/jacoco/index.xml")
        csv.destination file("${buildDir}/jacoco/index.csv")
        html.destination file("${buildDir}/jacoco/index.html")
    }
}
```
2. gradle build 수행 
빌드 후 다음 스크립트를 실행시켜줍니다
```
./gradlew jacocoTestReport
```
## 결과
- 81%
![image](https://github.com/TWOGATH3R/twogather-web-backend/assets/66842566/2f24074a-565a-401f-b2d0-a680efb2674f)

