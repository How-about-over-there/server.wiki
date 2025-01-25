## **🚨 문제 발생**

Redis를 사용하여 포인트 내역 조회를 캐싱하는 과정에서 다음과 같은 문제가 발생:

1. **`LocalDateTime` 직렬화 문제**:
    - Jackson이 기본적으로 Java 8 `LocalDateTime` 타입을 배열 형식으로 직렬화
    - 이로 인해 Redis에서 데이터를 직렬화/역직렬화할 때 오류 발생
2. **역직렬화 오류**:
    - Redis 캐시에서 데이터를 조회할 때, Jackson이 `LinkedHashMap`으로 데이터를 반환하며 특정 DTO 클래스로 캐스팅 실패
3. **`PageResponse` 처리 문제**:
    - `PageResponse`의 제네릭 타입 `T`(e.g., `PointHistoryResponse`)를 Jackson이 인식하지 못해 직렬화/역직렬화가 실패

## **💻 해결 과정**

### 1. `LocalDateTime` 배열 형식 직렬화 문제 해결

- **목적**: Jackson이 `LocalDateTime` 타입을 배열이 아닌 ISO-8601 형식으로 직렬화
- **시도한 방법**:
    
    ```java
    objectMapper.registerModule(new JavaTimeModule());
    objectMapper.disable(SerializationFeature.WRITE_DATES_AS_TIMESTAMPS);
    ```
    
- **결과**: 직렬화 문제는 해결되었으나 역직렬화 시 `LinkedHashMap` 캐스팅 문제가 발생

---

### 2. DefaultTyping 설정 추가

- **목적**: Redis 에서 객체 타입 정보를 포함해 정확히 역직렬화
- **시도한 방법**:
    
    ```java
    GenericJackson2JsonRedisSerializer serializer =
        new GenericJackson2JsonRedisSerializer(ObjectMapper.DefaultTyping.NON_FINAL);
    ```
    
- **결과**:
    - 날짜 형식은 제대로 출력되었으나, 응답 데이터에 `@class` 속성이 포함됨
    - 재요청 시 Jackson 이 `@class` 정보를 처리하지 못하며 역직렬화 오류 발생

---

### 3. `GenericJackson2JsonRedisSerializer` 대체

- **목적**: `@class` 속성 문제와 직렬화/역직렬화 문제를 동시에 해결
- **시도한 방법**:
    - `Jackson2JsonRedisSerializer`를 사용하여 응답 DTO 타입을 명시적으로 지정:
        
        ```java
        Jackson2JsonRedisSerializer<PointHistoryResponse> serializer =
            new Jackson2JsonRedisSerializer<>(PointHistoryResponse.class);
        serializer.setObjectMapper(objectMapper);
        ```
        
- **결과**:
    - 직렬화 및 역직렬화 문제가 모두 해결

---

### 4. `PageResponse` 제네릭 타입 처리 문제

- **문제**:
    - `Jackson2JsonRedisSerializer`로 응답 DTO 타입을 명시하는 방법을 사용했더니, `PageResponse<T>`의 제네릭 타입 `T`(`PointResponse`, `PointHistoryResponse`)를 Jackson 이 정확히 인식하지 못해 직렬화/역직렬화 실패
- **해결 방법**:
    - `PageResponse`를 위한 커스텀 Serializer(`PageResponseSerializer`)를 추가하여 해결:
        
        ```java
        RedisCacheConfiguration pageConfig = RedisCacheConfiguration.defaultCacheConfig()
            .entryTtl(Duration.ofMinutes(10))
            .serializeKeysWith(RedisSerializationContext.SerializationPair.fromSerializer(new StringRedisSerializer()))
            .serializeValuesWith(
                RedisSerializationContext.SerializationPair.fromSerializer(new PageResponseSerializer(objectMapper))
            );
        ```
       
- **결과**:
    - `PageResponse`의 직렬화 및 역직렬화 문제 해결

## **🔍 최종 해결**

1. **직렬화 및 역직렬화 설정**:
    - `Jackson2JsonRedisSerializer`로 DTO 타입 명시
    - `PageResponseSerializer`를 추가해 `PageResponse`의 직렬화/역직렬화 문제 해결

## **✨ 결론**

- 제네릭 타입 직렬화/역직렬화에는 Jackson의 기본 설정만으로는 부족하며, 커스텀 Serializer가 필요
    
    → `Jackson2JsonRedisSerializer`와 커스텀 Serializer를 활용해 모든 DTO 및 `PageResponse`의 직렬화/역직렬화 문제를 해결
    
- Redis 캐시의 설정은 데이터 구조와 사용 패턴을 고려해 설계해야 함
→ Redis 캐시에 데이터 타입별 설정을 적용해 유연성을 확보