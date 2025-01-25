## 문제상황

<aside>
💡

Redis **데이터 정합성**과 **원자성** 보장으로 동시성 문제 해결한 줄 알았지만 대량의 요청을 동시에 전송하는 경우 동시성 문제가 다시 발생

</aside>

- **빠른 메모리 기반 처리**: 데이터 처리가 CPU 바운드가 아닌 메모리 바운드 작업이라 매우 빠름.
- **단일 쓰레드로 동시성 문제 최소화**: 데이터 읽기/쓰기 작업이 순차적으로 처리되어 **락(lock) 없이도 동시성 문제가 발생하지 않는다.**

---

### **선착순 쿠폰이 3개 남은 시점에서 Jmeter 부하테스트로 동시의 1000명의 Request시 선착순 쿠폰 6개가 추가로 발급 되는 동시성 문제 발생.**

### 설정

쿠폰이 3개 남은 상황

쓰레드는 1000개로 설정

최대 발급 수량이 3개라 발급 수량이 3개가 나와야 된다.

그러나 9개 발급..

### jmeter test → 최대 발급 수량 3개, 쓰레드 1000개 lamp up 1, loop 1

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/cf245624-7058-4162-8dc5-2442e1114c50/image.png)

---

### **수정 전 코드를 보면 수량 감소, 증가, 중복 체크 등 코드가 분리되어 있는데 멀티 쓰레드로 Redis 호출 시 Race Condition 문제 발생**

## 수정 전 코드

### 현재 코드는 다 나눠져 있다.

- Redis에서 이미 발급된 쿠폰인지 check 코드
    
    ```java
    // 이미 발급된 쿠폰인지 check
        private void checkAlreadyIssued(String userId, String couponId){
    
            if(redisRepository.existsIssuedCouponByUserId(userId, couponId)){
                throw new CustomCouponException(ErrorCode.DUPLICATED_ISSUED_COUPON);
            }
    
        }
    ```
    

### 선착순 쿠폰 발급

- 최대 발급 수량 차감
    
    ```java
    public Long decreaseCouponQuantity(String eventId, String couponId) {
            return countRedisTemplate.opsForValue()
                    .decrement(EVENT_PREFIX + eventId + COUPON_PREFIX + couponId);
        }
    ```
    
- 0보다 낮아지면 +1 다시 증가, produce 메시지 발행(이벤트 종료)
    
    ```java
    if(couponQuantity != null && couponQuantity < 0){
                redisRepository.increaseCouponQuantity(eventId, couponId);
                couponErrorProducer.sendEventClosed(eventMapper.toProduce(eventId, EventStatus.OUT_OF_STOCK));
                throw new CustomCouponException(ErrorCode.CURRENT_EVENT_END_TO_OUT_OF_STOCK);
            }
    ```
    
- 발급을 할 수 있으면 issueCoupon으로 set을 만들어 add, expire 시간 설정, 있으면 그냥 add
    
    ```java
    public void issueCoupon(String userId, String couponId, LocalDateTime eventEndDate) {
            String key = COUPON_PREFIX + couponId;
            String value = USER_PREFIX + userId;
            Duration expired = calculateTTL(eventEndDate);
    
            if (Boolean.FALSE.equals(redisTemplate.hasKey(key))) {
                redisTemplate.opsForSet().add(key, value);
                redisTemplate.expire(key, expired);  // 만료 시간 설정
            } else {
                redisTemplate.opsForSet().add(key, value);  // 이미 Set이 있으면 값만 추가
            }
        }
    ```
    

### 무제한 쿠폰 발급

- 발급을 할 수 있으면 issueCoupon으로 set을 만들어 add, expire 시간 설정, 있으면 그냥 add
    
    ```java
    public void issueCoupon(String userId, String couponId, LocalDateTime eventEndDate) {
            String key = COUPON_PREFIX + couponId;
            String value = USER_PREFIX + userId;
            Duration expired = calculateTTL(eventEndDate);
    
            if (Boolean.FALSE.equals(redisTemplate.hasKey(key))) {
                redisTemplate.opsForSet().add(key, value);
                redisTemplate.expire(key, expired);  // 만료 시간 설정
            } else {
                redisTemplate.opsForSet().add(key, value);  // 이미 Set이 있으면 값만 추가
            }
        }
    ```
    

## 해결방안

### **Java 기반 동시성 제어**

- **Synchronized Block 제외 이유**
    
    Java에서 제공하는 락킹 기법들은 단일 JVM 내에서만 동작하며, Scale-Out 환경(다중 WAS 서버)에서 동시성 제어를 보장할 수 없다.
    
    현재 MSA환경의 프로젝트를 개발하고 있어 Scale-Out할 수 있어 제외!
    
    여러 WAS에서 병렬적으로 쿠폰 발급 요청을 처리해야 하는 환경에서는 적합하지 않다!
    

### **DB 기반 동시성 제어**

1. **Pessimistic Lock (비관적 락)**
2. **Optimistic Lock (낙관적 락)**
- DB 기반 락 제외
    - **DB 락은 트랜잭션 단위로 동작**하며, **락을 사용하는 동안 다른 요청들이 해당 자원을 대기**해야 한다. → 빠른 처리가 필요한데 부적절하다.
    - 쿠폰 발급 같은 대규모 트래픽이 동시에 몰리는 상황에서는 대기 요청이 폭발적으로 증가하여 **응답 시간이 지연**되고, 시스템의 병목 현상이 발생 할 수 있다.

### **Redis 기반 동시성 제어**

- **Distributed Lock (Redisson) 제외 이유**
    - 락을 사용하면 여러 요청이 하나의 자원(쿠폰)에 대해 순차적으로 처리되므로, **처리량(Throughput)이 감소한다. (현재 빠른 처리량이 필요)**
    - **추가적인 락 관리 비용**
        - 분산 락은 락 획득/해제를 위해 추가적인 Redis 명령이 필요하며, 이로 인해 **오버헤드**가 발생
        - 현재 쿠폰 발급은 대규모 트래픽이기 때문에 락 관리 명령이 Redis에 부하가 올 수 있어 제외
    - **데드락**이나 **불필요한 락 유지** 문제가 발생할 가능성
- **LuaScript 선택! → 이유?**
    - **원자적 연산 보장**
    - LuaScript는 Redis 내에서 **단일 명령처럼 실행되어**, 락 없이도 **동시성 제어**를 처리 가능
    - 분산 락은 락 획득 및 해제를 위해 여러 번의 Redis 호출이 필요하지만, LuaScript는 **단일 호출로 처리 가능!**
    - 쿠폰 발급 로직을 LuaScript로 작성하면, **모든 작업을 한 곳에서 처리**하므로 코드가 간결하고 유지보수가 용이
    - 동시성 문제, 순서보장 문제 같이 해결하며 처리량 증가 가능!! → 쿠폰 발급의 대규모 트래픽에 좋다고 판단
- LuaScript 적용 코드
    
    ```java
    @Bean
        public DefaultRedisScript<String> limitedCouponIssueScript() {
            String script = """
                    if redis.call('SISMEMBER', KEYS[2], ARGV[1]) == 1 then
                        return '2'
                    end
                    
                    local count = redis.call('DECR', KEYS[1])
                    if tonumber(count) < 0 then
                        redis.call('INCR', KEYS[1])
                        return '3'
                    end
                    
                    redis.call('SADD', KEYS[2], ARGV[1])
                    
                    if redis.call('SCARD', KEYS[2]) == 1 then
                        redis.call('EXPIRE', KEYS[2], ARGV[2])
                    end
                    
                    return '1'
                    """;
            return new DefaultRedisScript<>(script, String.class);
        }
    ```
    

<aside>
💡

- **쿠폰 발급은 대규모 트래픽 처리와 빠른 응답 속도가 중요하다고 생각**
- 락 관리가 필요 없는 **LuaScript를 활용한 처리 방식**이 분산 락보다 **성능, 안정성, 확장성 측면에서 훨씬 더 적합하다고 생각해 선택!**
</aside>

---

### 동시성 문제, 순서보장 해결 → `*Jmeter Test*`

### 쿠폰 최대발급 수량 1개, 1000개의 쓰레드 동시요청 상황(에러율 99.99%)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/c55aa83c-df6b-4ec0-b65a-9edd40a2772f/9ea1d3de-37a4-4f82-aad8-60a62857ed93.png)

### DB(1개만 발급 된 것 확인)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/20684f28-21b0-4357-8b04-aec4dfb12bd2/image.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/6fa175aa-a9ee-44cd-a9e5-03ea9474e3fe/image.png)