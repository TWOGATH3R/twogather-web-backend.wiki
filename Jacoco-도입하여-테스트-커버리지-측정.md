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
3.(option) Lombok을 결과에서 제외하고 싶다면
1. 루트 디렉터리 하휘에 lombok.config파일을 만듭니다
2. 아래 코드를 집어넣습니다.
```
lombok.addLombokGeneratedAnnotation = true
```
4. (option) 특정 경로에 대해 제외하고 싶다면
- 다음코드를 참고합니다
```
jacocoTestReport {
        //Querydsl의 Qxxx 제외
	def Qdomains = []

	for (qPattern in '**/QA'..'**/QZ') {
		Qdomains.add(qPattern + '*')
	}

	afterEvaluate {
		classDirectories.setFrom(
				files(classDirectories.files.collect {
					fileTree(dir: it, excludes: [
							"com/twogather/twogatherwebbackend/service/Email*", //특정 class제외
							"com/twogather/twogatherwebbackend/exception/**",
							"**/*Dto*",
							"**/*Application*",
							"**/*Config*"
					] + Qdomains)
				})
		)
	}

}
```

## 결과
- 81%
![image](https://github.com/TWOGATH3R/twogather-web-backend/assets/66842566/2f24074a-565a-401f-b2d0-a680efb2674f)
- missed instructions: 실행되지 않은 개별 코드 줄
- missed branches: 제어 흐름 문 내에서 테스트되지 않은 실행 경로를 나타냅니다. 
- (커버리지 높일 계획중)