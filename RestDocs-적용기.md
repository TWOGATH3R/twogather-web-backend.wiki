# 문제상황
- 프론트엔드와 소통을 하려면 API 문서가 필요합니다
- 문서에 변경사항이 생길때, 매번 변경해주기보다 테스트를 통해서 검증이 된 경우 문서로 만들고, 어느정도 자동화된 도구를 사용한다면 수정사항을 놓치지 않고 반영할 수 있습니다
- 그 중에서 RestDocs를 선택하였습니다
- 다음 링크에서 RestDocs를 사용한 배경과 이유에 대해서 확인할 수 있습니다
- [RestDocs 도입 배경](https://github.com/TWOGATH3R/twogather-web-backend/wiki/%EC%95%84%ED%82%A4%ED%85%8D%EC%B3%90-%EC%84%A4%EA%B3%84)
- API문서는 개발 초기단계부터 있어야했고, 구현이 완료되진 않은 상태에서도 API문서가 필요했습니다
- Mocking과 RestDocs를 활용하여 Controller, Service에 대한 껍데기를 만들어 놓고, 이를 바탕으로 문서를 작성해 놓은 뒤에 구현을 하는식으로 진행하였습니다
- 구현 이전에 API문서를 빨리 작성할 수 있었고, 어느정도의 예외를 잡아주는 역할도 할 수 있었습니다.


# 도입
## 1. 의존성주입
```
plugins {
    **(생략)**
    // asciidoctor 플러그인 적용(gradle7 버전 이상부터는 jvm 사용)
		id "org.asciidoctor.jvm.convert" version "3.3.2"
}

group = 'com.pickpick'
version = '0.0.1-SNAPSHOT'
sourceCompatibility = '11'

configurations {
    asciidoctorExtensions  // dependencies 에서 적용한거 추가
    compileOnly {
        extendsFrom annotationProcessor
    }
    querydsl.extendsFrom compileClasspath
}

repositories {
    mavenCentral()
}

dependencies {
    **(생략)**
    // asciidoctor extension 추가
		// 최종 .adoc 파일에서 operation을 사용하여 snippet 조각들을 연동할 수 있음
		asciidoctorExtensions 'org.springframework.restdocs:spring-restdocs-asciidoctor'
    // mockMvc 를 사용하여 restdocs 하도록
		testImplementation 'org.springframework.restdocs:spring-restdocs-mockmvc'
}

ext {
		//아래에서 사용할 변수 선언
    snippetsDir = file('build/generated-snippets')
}

test {
		// test의 output의 결과를 위에서 선언한 변수(build/generated-snippets)에 추가
    outputs.dir snippetsDir
    useJUnitPlatform()
}

// asciidoctor 설정
asciidoctor {
    configurations 'asciidoctorExtensions'
    inputs.dir snippetsDir
    dependsOn test
}

// asciidoctor 가 실행될 때, 하단 경로 하위의 파일 삭제
asciidoctor.doFirst {
    delete file('src/main/resources/static/docs')
}

// bootJar 시 실행
bootJar {
    dependsOn asciidoctor
    copy {
        from "${asciidoctor.outputDir}"
        into 'static/docs'
    }
}

// from의 파일을 into로 카피
task copyDocument(type: Copy) {
    dependsOn asciidoctor
    from file("build/docs/asciidoc")
    into file("src/main/resources/static/docs")
}

// build시 copydocument 실행
build {
    dependsOn copyDocument
}

tasks.named('test') {
    useJUnitPlatform()
}
```

## 2. Test Class에 적용하기
```java
@AutoConfigureRestDocs
@AutoConfigureMockMvc(addFilters = false)
@WebMvcTest(CategoryController.class)
public class CategoryControllerTest extends ControllerTest{
    @MockBean
    private CategoryService categoryService;

    @Test
    @DisplayName("카테고리 정보 얻어오기")
    public void getCategoryInfos_WhenGetCategoryThenAllCategoryInfos() throws Exception {
        //given
        when(categoryService.getCategoryInfos()).thenReturn(CATEGORY_RESPONSE_LIST);
        //when
        //then

        mockMvc.perform(get("/api/categories")
                        .contentType(MediaType.APPLICATION_JSON)
                        .characterEncoding("UTF-8")
                )
                .andExpect(status().isOk())
                .andDo(document("category/get",
                        getDocumentRequest(),
                        getDocumentResponse(),
                        responseFields(
                                fieldWithPath("data[].categoryId").type(JsonFieldType.NUMBER).description("카테고리 고유 ID"),
                                fieldWithPath("data[].name").type(JsonFieldType.STRING).description("카테고리이름")

                        )
                ));

    }
```

## 3. Gradle Build 후 .adoc 파일 확인
- ![image](https://github.com/TWOGATH3R/twogather-web-backend/assets/66842566/eee7718e-7d33-48ae-9bb4-c3d646242cf8)

## 4. /src/docs/하위에 추가하고 싶은 .adoc파일을 생성
- ![image](https://github.com/TWOGATH3R/twogather-web-backend/assets/66842566/08b76b56-cb1f-4b89-982c-8d55c8bbd1f6)
- .adoc파일안에 넣고 싶은 (3번에서 만들어진) .adoc파일을 첨부하고 설명을 덧붙입니다
```
= TwoGather API Spec Docs
api spec 문서
:doctype: book
:icons: font
:source-highlighter: highlightjs
:toc: left
:toclevels: 2
:sectlinks:
== Error
HTTP/1.1 400 Bad Request
Content-Type: application/json
{
    "message": "예외 메시지"
}
== Auth
=== Login
- 로그인을 완료하면 RefreshToken과 AccessToken을 발급합니다
operation::auth/login/[snippets='http-request,request-fields,http-response,response-fields']
```

## 문제상황
- 문서를 작성하는데는 성공하였으나 다음과 같은 불편함이있었습니다.
- 필수값 여부/format/type등이 표시 되지 않았습니다
- 해당 api를 보내는데 필요한 권한이 없었습니다
- 그래서 다음과 같은 templates를 test resources 하위에 만들어주고, 필요한 권한에 대한 api에 대한 설명을 index.adoc에 추가시켜줬습니다
- ![image](https://github.com/TWOGATH3R/twogather-web-backend/assets/66842566/777e1de8-c048-40e5-a7b0-d90c25473b03)
- 사용한 template코드는 다음과 같습니다

#### request-fields.snippet
```
|===
|필드명|타입|필수값|양식|설명
{{#fields}}
|{{#tableCellContent}}`+{{path}}+`{{/tableCellContent}}
|{{#tableCellContent}}`+{{type}}+`{{/tableCellContent}}
|{{#tableCellContent}}{{^optional}}true{{/optional}}{{/tableCellContent}}
|{{#tableCellContent}}{{#format}}{{.}}{{/format}}{{/tableCellContent}}
|{{#tableCellContent}}{{description}}{{/tableCellContent}}
{{/fields}}
|===
```

#### 완성된 index.adoc
```
== Auth
=== Login
- 로그인을 완료하면 RefreshToken과 AccessToken을 발급합니다
- 필요권한: `ALL`
operation::auth/login/[snippets='http-request,request-fields,http-response,response-fields']
== Member
=== Password-Verification
- 필요권한: `인증`
operation::member/verify-password/[snippets='http-request,path-parameters,request-fields,http-response,response-fields']
=== Password-Change
- 필요권한: `인증`
- 인증을 거친 사용자만이 비밀번호를 변경할 수 있습니다
operation::member/change-password/[snippets='http-request,path-parameters,request-fields,http-response']
```
![image](https://github.com/TWOGATH3R/twogather-web-backend/assets/66842566/5ad844ba-21b2-4ead-b77a-65ffeeb20e84)