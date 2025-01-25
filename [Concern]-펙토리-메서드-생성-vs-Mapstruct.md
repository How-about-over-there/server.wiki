**팩토리 메서드 사용보다 Mapstruct를 사용한 이유 → 유지보수성과 확장성**

1. MapStruct는 매핑을 중앙에서 관리하기 때문에 유지보수 쉬움.
2. 변경 사항이 있을 때 매핑 인터페이스나 커스텀 로직만 업데이트하면 된다!!

**일관성 확보**: 변환 로직의 표준화로 코드 품질을 높입니다.

<aside>
💡

한 곳에서 객체를 convert하는 것을 관리 가능

</aside>

**QueryDSL과의 조합 이점**

1. QueryDSL은 데이터베이스 조회에만 집중하고, MapStruct는 매핑에만 집중하여 관심사를 분리
2. MapStruct의 매핑 메서드를 활용하여 다양한 서비스 레이어에서 DTO 변환 로직을 재사용할 수 있습니다.

### Mapper 코드

- mapper로 일관성 있게 분리해 주입받아 사용한다!
    
    ```java
    @Mapper(componentModel = "spring")
    public interface EventMapper {
    
        @Mapping(target = "coupon.id", source = "coupon.id")
        @Mapping(target = "description", source = "request.eventDescription")
        @Mapping(target = "eventStatus", constant = "DEFAULT")
        CouponEvent toEntity(EventCreateRequest request, Coupon coupon);
    ```
    
- QueryDSL에서 사용
    
    ```java
    @Override
        public Page<EventSearchResponse> searchEventByRole(EventSearchRequest request, Pageable pageable) {
    
            BooleanBuilder booleanBuilder = getBooleanBuilder(request);
    
            List<CouponEvent> couponEvents = queryFactory
                    .selectFrom(couponEvent)
                    .where(booleanBuilder)
                    .where(booleanBuilder)
                    .orderBy(getOrderSpecifiers(pageable, SORT_PARAMS))
                    .offset(pageable.getOffset())
                    .limit(pageable.getPageSize())
                    .fetch();
    
    				// MapStruct 사용!
            List<EventSearchResponse> results = couponEvents.stream()
                    .map(eventMapper::toEventResponseDTO)
                    .toList();
    
            Long total = Objects.requireNonNullElse(
                    queryFactory
                            .select(couponEvent.count())
                            .from(couponEvent)
                            .where(booleanBuilder)
                            .fetchOne(),
                    0L)
                    ;
    
            return new PageImpl<>(results, pageable, total);
    ```
    

### Jmter Test로 성능과 응답 속도 거의 동일 한 것 Check

### factory 메서드(thread 1000개, lamp up 1, loop 1) ThroughPut 206.1/sec

![스크린샷 2025-01-13 212717](https://github.com/user-attachments/assets/b16da128-b89d-4170-8009-f3597a68ff62)


### mapstruct (thread 1000개, lamp up 1, loop 1) ThroughPut 202.3/sec

![스크린샷 2025-01-13 213345](https://github.com/user-attachments/assets/e206bb30-c14a-4f12-a26b-e81f62323ea4)
