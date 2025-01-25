### Slice 문제

- 원인
    - FeignClient는 반환 데이터를 직렬화된 JSON 형식으로 받아 Java 객체로 변환.
    - `Slice`는 Spring Data에서 사용하는 데이터 페이지 처리 객체로, 직접 JSON 직렬화를 지원하지 않음. 또한 Spring 내부에서 사용되는 타입이기 때문에 FeignClient에서 JSON 매핑이 어려움.
- 해결
    - `SliceResponse`로 대체
    - `Slice` 대신 JSON 직렬화와 역직렬화가 가능한 DTO(`SliceResponse`)를 정의.
    - API 호출 시 데이터를 직접 `SliceResponse`로 매핑하여 사용.
    
    ```java
    public record SliceResponse<T>(
        boolean hasNext,
        int sliceNumber,
        int numberOfElements,
        List<T> content
    ) {
        public static <T> SliceResponse<T> of(Slice<T> slice) {
            return new SliceResponse<>(
                slice.hasNext(),
                slice.getNumber(),
                slice.getNumberOfElements(),
                slice.getContent()
            );
        }
    }
    
    // controller
     @GetMapping
     public ApiResponse<SliceResponse<LodgeDateReadResponse>> read(...) {}
    ```
    

### @ModelAttribute에 Get 요청시 Post 요청으로 변환되는 문제

- 원인
    
    ```java
    @GetMapping("/api/v1/lodge-dates")
    ApiResponse<SliceResponse<LodgeDateReadResponse>> readAll(
        @PageableDefault(size = 30)
        @SortDefault(sort = "date", direction = Direction.ASC)
        Pageable pageable,
        @ModelAttribute LodgeDateSearchParams searchParams
    );
    ```
    
    - FeignClient가 GET 요청을 보내면 Spring은 LodgeDateSearchParams 객체를 요청에 바인딩하려고 시도합니다. 그러나 FeignClient는 GET 요청에 대한 URL 쿼리 매개변수로 @ModelAttribute를 직렬화하는 방법을 모르고 대신 요청 본문을 생성하여 HTTP 메서드가 POST로 변경됩니다.
    - @ModelAttribute는 요청 본문(주로 POST 또는 PUT)의 데이터를 바인딩하도록 설계되었습니다.
    GET 요청의 경우 데이터는 URL의 쿼리 매개변수로 전달되어야 합니다.
    FeignClient는 @ModelAttribute 객체를 본문이 필요한 것으로 해석하는데, 이는 GET 메서드와 충돌합니다.
    
    ```java
    // Error
    org.springframework.web.HttpRequestMethodNotSupportedException: Request method 'POST' not supported
    
    ```
    
- 해결
    - @Requestparam을 사용하여 모든 필드가 URL의 쿼리 매개 변수로 직렬화되어 불필요한 객체 바인딩 및 메소드 불일치를 피합니다.
    
    ```java
    @GetMapping("/api/v1/lodge-dates")
    ApiResponse<SliceResponse<LodgeDateReadResponse>> readAll(
        @PageableDefault(size = 30)
        @SortDefault(sort = "date", direction = Direction.ASC)
        Pageable pageable,
        @RequestParam String lodgeId,
        @RequestParam LocalDate start,
        @RequestParam LocalDate end
    );
    ```