### 🔆문제상황

### N+1문제 발생(2번 Select 해야 하는 문제)

```java
// 이벤트 상태값이 DEFAULT 이벤트 id로 있는지 db에 체크
        CouponEvent event = couponEventRepository.findByIdAndEventStatusAndIsDeleteFalse(request.eventId(), EventStatus.DEFAULT)
                .orElseThrow(() -> new CustomCouponException(ErrorCode.EVENT_NOT_FOUND));

        // Couponid로 쿠폰 있는지 db 체크
        Coupon coupon = checkExistsCoupon(request.couponId());
        
        private Coupon checkExistsCoupon(String couponId) {

        return couponRepository.findByIdAndIsDeleteFalse(couponId)
                .orElseThrow(() -> new CustomCouponException(ErrorCode.COUPON_NOT_FOUND));
    }
```

`Coupon` 필드가 **`FetchType.LAZY`**로 설정되어 있기 때문에 `event.getCoupon().getId()`를 호출했을때 **`Coupon` 엔티티에 대한 SELECT 쿼리**가 발생.

### 🔆해결방안

1. Join Fetch 사용
2. Entity Graph 사용
3. FetchType. Eager 사용 

### 🔆해결

### `CouponEvent`와 `Coupon테이블` 함께 조회하며 N+1 문제 Join Fetch로 해결!

```java
   @Query("SELECT ce FROM CouponEvent ce JOIN FETCH ce.coupon 
   WHERE ce.id = :eventId AND ce.eventStatus = :eventStatus AND ce.isDelete = false")
   Optional<CouponEvent> findByIdAndEventStatusAndIsDeleteFalse(
   @Param("eventId") String eventId, @Param("eventStatus") EventStatus eventStatus);
```