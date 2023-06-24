# 문제 상황
- A라는 테스트를 위해 B,C,D 등의 기본 데이터 셋이 필요한 경우가 많았습니다
- 이를 위해서 SQL 파일을 사용하여 초기 데이터를 넣는 방법도 있었지만, SQL파일 보단 코드를 재활용하는 것이 더 재활용측면에서도, 가독성측면에서도 좋을 것 같다는 판단을 하였습니다.
- 메서드를 활용하여 하고자하는 행위를 명확히 할 수 있으며, 변수를 활용하여 저장한 데이터에 대한 참조도 쉽게 가능했습니다.

# 문제점
- 다음 코드는 doPost라는 제네릭 메서드를 활용하여 다양한 request를 허용하여, 재활용성을 높여보려고는 했으나, 가독성이 떨어지고 테스트 메서드의 길이가 너무 길다는 단점이 있었습니다.
```java
public class BusinessHourAcceptanceTest extends AcceptanceTest{

    @Autowired
    private ConsumerRepository consumerRepository;

    @Test
    @DisplayName("save: 열린 날만 요청해도 영업안하는요일까지 포함해서 응답으로 줘야한다")
    public void whenOnlyOpenDaysProvided_thenResponseIncludesClosedDays(){
        //given
        doPost(OWNER_URL, OWNER_SAVE_UPDATE_REQUEST, MemberResponse.class);
        Tokens myToken = doLogin(LOGIN_URL, OWNER_LOGIN_REQUEST);

        validatorWillPass();
        StoreResponse storeResponse =
                doPost(STORE_URL,
                        myToken.getRefreshToken(),
                        myToken.getAccessToken(),
                        STORE_SAVE_REQUEST,
                        StoreResponse.class);

        Long storeId = storeResponse.getStoreId();
        BusinessHourController.BusinessHourSaveUpdateListRequest request = createBusinessHourRequest(storeId);

        consumerRepository.save(ADMIN);
        Tokens adminToken = doLogin(LOGIN_URL, ADMIN_LOGIN_REQUEST);
        String approveStoreUrl = "/api/admin/stores/" + storeId;
        doPatch(approveStoreUrl, adminToken.getRefreshToken(), adminToken.getAccessToken());

        String url = "/api/stores/" + storeId + "/business-hours";

        //when, then
        given().contentType("application/json")
                .body(request)
                .header(constants.ACCESS_TOKEN_HEADER, myToken.getAccessToken())
                .header(constants.REFRESH_TOKEN_HEADER, myToken.getRefreshToken())
                .when()
                .post(url)
                .then()
                .log().all()
                .statusCode(201)
                .body("data", hasSize(7))
                .body("data.find { it.dayOfWeek == 'MONDAY' && it.isOpen == true && it.startTime == '09:00' && it.endTime == '16:00' }", notNullValue())
                .body("data.find { it.dayOfWeek == 'TUESDAY' && it.isOpen == false }", notNullValue())
                .body("data.find { it.dayOfWeek == 'WEDNESDAY' && it.isOpen == false }", notNullValue())
                .body("data.find { it.dayOfWeek == 'THURSDAY' && it.isOpen == true && it.startTime == '09:00' && it.endTime == '16:00' }", notNullValue())
                .body("data.find { it.dayOfWeek == 'FRIDAY' && it.isOpen == false }", notNullValue())
                .body("data.find { it.dayOfWeek == 'SATURDAY' && it.isOpen == false }", notNullValue())
                .body("data.find { it.dayOfWeek == 'SUNDAY' && it.isOpen == false }", notNullValue());
    }
}
```
```java
 protected <T, R> R doPost(String path, String refreshToken, String accessToken, T request, Class<R> responseClass) {

        com.twogather.twogatherwebbackend.dto.Response response = given()
                .header(constants.REFRESH_TOKEN_HEADER, constants.TOKEN_PREFIX + refreshToken)
                .header(constants.ACCESS_TOKEN_HEADER, constants.TOKEN_PREFIX + accessToken)
                .contentType(MediaType.APPLICATION_JSON_VALUE)
                .when()
                .body(request)
                .post(path)
                .then()
                .log().all()
                .statusCode(HttpStatus.CREATED.value())
                .extract().as(com.twogather.twogatherwebbackend.dto.Response.class);

        return objectMapper.convertValue(response.getData(), responseClass);
    }

```
- doPost라는 메서드도 넘어오는 parameter의 유무에 따라 같은 이름으로 여러 메서드가 정의되어있었는데
- 이를 모두 하나의 메서드에서 처리하도록 다음과 같이 리팩토링하였습니다.
```java
    protected <T> ValidatableResponse doPost(String path, String refreshToken, String accessToken, T requestBody) {

        RequestSpecification requestSpec = given()
                .contentType(MediaType.APPLICATION_JSON_VALUE);

        Optional.ofNullable(refreshToken).ifPresent(token -> requestSpec.header(constants.REFRESH_TOKEN_HEADER, constants.TOKEN_PREFIX + token));
        Optional.ofNullable(accessToken).ifPresent(token -> requestSpec.header(constants.ACCESS_TOKEN_HEADER, constants.TOKEN_PREFIX + token));
        Optional.ofNullable(requestBody).ifPresent(requestSpec::body);

        return requestSpec
                .when()
                .post(path)
                .then()
                .log().all();
    }
```
- 여러 테스트에서는 같은 행위가 반복적으로 필요했고, 이를 메서드로뽑아 가독성을 높이고, acceptanceTest에 한데 모아 재활용성을 높였습니다
- 그 결과 다음과 같이 테스트 메서드의 길이가 줄어들고, 가독성 있어졌습니다
```java
public class BusinessHourAcceptanceTest extends AcceptanceTest{

    @BeforeEach
    public void init(){
        super.setUp();
        registerOwner();//사업자를 등록합니다
        registerStore();//가게를 등록합니다
        approveStore();//가게를 관리자가 승인해줍니다
        url = "/api/stores/" + storeId + "/business-hours";
    }

    private String url;

    @Test
    @DisplayName("save: 열린 날만 요청해도 영업안하는요일까지 포함해서 응답으로 줘야한다")
    public void whenOnlyOpenDaysProvided_thenResponseIncludesClosedDays(){
        //given
        BusinessHourSaveUpdateListRequest saveRequest = createBusinessHourRequest(storeId);
        doPost(url, ownerToken.getRefreshToken(), ownerToken.getAccessToken(), saveRequest)
                .statusCode(HttpStatus.CREATED.value())
                .body("data", hasSize(7))
                .body("data.find { it.dayOfWeek == 'MONDAY' && it.isOpen == true && it.startTime == '09:00' && it.endTime == '16:00' }", notNullValue())
                .body("data.find { it.dayOfWeek == 'TUESDAY' && it.isOpen == false }", notNullValue())
                .body("data.find { it.dayOfWeek == 'WEDNESDAY' && it.isOpen == false }", notNullValue())
                .body("data.find { it.dayOfWeek == 'THURSDAY' && it.isOpen == true && it.startTime == '09:00' && it.endTime == '16:00' }", notNullValue())
                .body("data.find { it.dayOfWeek == 'FRIDAY' && it.isOpen == false }", notNullValue())
                .body("data.find { it.dayOfWeek == 'SATURDAY' && it.isOpen == false }", notNullValue())
                .body("data.find { it.dayOfWeek == 'SUNDAY' && it.isOpen == false }", notNullValue());
    }
}
```