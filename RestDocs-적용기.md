# RestDocs 도입 배경
- API 문서는 프론트엔드와의 원활한 소통을 위해 필수적입니다. 문서의 변경사항을 수동으로 갱신하는 것은 불편하며, 실수의 여지도 있습니다. 
- 이런 문제를 해결하기 위해 자동 문서화 도구를 찾게 되었고, RestDocs를 선택하게 되었습니다.

# RestDocs의 주요 장점은 다음과 같습니다:
- 테스트 기반: RestDocs는 테스트를 기반으로 문서화를 진행하므로, 문서는 항상 최신 상태를 유지하며 실제 API와 불일치하는 문제가 발생할 가능성이 적습니다.
- 명확성과 정확성: 다른 도구들에 비해 RestDocs는 자동화의 수준이 적절하여, 개발자가 의도한 정보만을 문서에 포함시킬 수 있습니다.
- 다양한 형식 지원: RestDocs는 다양한 형식 (예: Markdown, Asciidoc)의 문서를 생성할 수 있어, 팀의 요구사항에 따라 적절한 형식을 선택할 수 있습니다.

# Mocking을 활용한 문서화 진행:
- 개발 초기 단계에서 API 문서화의 중요성을 인지하여, 실제 구현 전에 Mocking을 활용한 문서화를 시작하였습니다. Controller 단은 완성되어 있었고, Service와 Repository는 껍데기만 준비되어 있었습니다. 실제 데이터를 반환한다고 가정하고 API 문서를 작성하였고, 구현의 세부 내용은 차차 진행하면서 추가하였습니다. 
- 이 접근 방식은 빠른 문서 제공을 가능하게 하였습니다. 
- 물론 이 방식으로는 전체 프로세스에 대한 완전한 테스트는 진행되지 않았지만, 초기 단계에서 API 문서를 제공해야 했기 때문에 선택하게 되었습니다. 
- Mocking을 통한 이러한 방식은 Controller의 잘못된 인수 전달이나 API 경로 설정 등의 문제를 사전에 발견하는 데 큰 도움을 주었습니다.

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