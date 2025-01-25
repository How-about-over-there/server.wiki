`before&after 캡쳐본 / 개선된 수치 / 개선방법 / 의사결정 과정`

### 문제발생

Kafka를 기술적 의사결정을 통해 선택하며 개발하면서 Jmeter로 자동 커밋일때 비동기 처리로 요청응답은 빠르게 처리 되었으나 RDBMS의 병목이 있었으며 10만개의 데이터가 맞춰지는데 약 20분 이상이 소요되었다.

이유는?

**Consumer lag 문제였다. Consumer Group**이 특정 토픽의 메시지를 처리하는 속도가 **Producer**가 메시지를 생성하는 속도를 따라잡지 못할 때 발생하면서 이로 인해 Consumer Group이 처리해야 할 **오프셋의 차이**가 누적되며 지연(lag)이 발생하고 Rebalancing 때문 성능 저하 문제도 있었다.

### Consumer lag 증가 시 발생하는 문제

- **실시간성 손실**: 데이터를 소비해야 할 애플리케이션에서 실시간으로 처리가 불가능.
- **데이터 유실 위험**: 메시지의 Retention Time(기본 7일)을 초과하면 데이터가 삭제될 위험.
- **시스템 장애**: Consumer가 Lag을 따라잡으려 할 때 리소스가 과도하게 소모되어 추가적인 문제가 발생할 가능성.

### 모니터링 도입(Promethues + Grafana)

정확한 병목 지점과 분석을 위하여 Consumer lag를 모니터링 하기 위해 Promethues, Grafana를 도입하였다.

### Before - 수동 커밋으로 변경

<aside>
💡

Test가 너무 오래걸려 끊어 버렸다.

</aside>

### 무제한 쿠폰 test - number : 1000, Ramp-up : 1, Loop Count : 100  - 10만개 기준

- 초기 Jmeter test, 27000개 정도에도 1분 13초 소요, ThroughPut 379.0/sec, lag 10분지나도 끝나지 않았다.
    
    ### 27000개 정도에 1분 13초 소요, ThroughPut 379.0/sec
    
    ![스크린샷 2025-01-15 173350.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/8c48f793-9097-438a-9f13-33b011b8fbd1/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2025-01-15_173350.png)
    
    ### Consumer lag(17:32:45 ~ 17:42:00 약 10분이 지났었을때 끝나지 않았다.
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/92e5f857-ed76-4813-891c-dc47e9b6c558/image.png)
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/4453e919-05d6-48eb-b6a7-3950ae28adeb/image.png)
    
- 수동 커밋으로 바꾼 후 Jmeter test, 10만개 2분 4초 소요, 808.1/sec, Consumer lag 약 20분 소요
    
    ### ThroughPut 808.1/sec
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/bb725e36-5a93-4aa6-9fa4-0fa657f23ab2/image.png)
    
    ### Consumer lag (20:45 ~ 약 20분 소요
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/db559b2e-f9bc-4439-8078-1c7a9a29fc3f/image.png)
    

### 선착순 쿠폰 test - 쓰레드 1000, Ramp-up Period 1, Loop count 13 → 13000개 기준

- LuaScript 적용했지만 Batch Listener 적용 안했을 시 test
    
    ### ThroughPut 534.3/sec
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/ca60e3ab-4d35-483c-8b61-732ca21dad99/image.png)
    
    ### Consumer lag(22:27:30 ~ 22:30:15 → 2분 45초 소요)
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/729490e7-c749-409f-9071-36a4a9b6dbdb/image.png)
    

<aside>
💡

최대 발급 수량은 9950개로 test해 의도한 에러율 23% 

Consumer lag(22:27:30 ~ 22:30:15 → 2분 45초 소요)

</aside>

### After

### 무제한 쿠폰 test - number : 1000, Ramp-up : 1, Loop Count : 100  - 10만개 기준

- 최종 개선 된 무제한 쿠폰 Jmeter test, ThroughPut  1300.8/sec, consumer lag 1분 45초 소요(consumer 5, partition 5) TPS, 응답시간 체크
    
    ### ThroughPut 1300.8/sec
    
    ![스크린샷 2025-01-20 231257.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/16ef92db-fcf8-4304-b9e9-ae51bfd99e83/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2025-01-20_231257.png)
    
    ### Response Time ms
    
    ![스크린샷 2025-01-20 231324.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/8756dbea-2781-4be1-9c97-6d604c4cd376/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2025-01-20_231324.png)
    
    ### TPS
    
    ![스크린샷 2025-01-20 231338.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/8bec7b7c-569f-41a0-9c14-85da80d23531/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2025-01-20_231338.png)
    
    ### 23:11:15 ~ 23:13:00 → Consumer lag 1분 45초 소요
    
    ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/ba35eb98-0dae-4016-883f-84deab811387/image.png)
    

<aside>
💡

23:11:15 ~ 23:13:00 → Consumer lag 1분 45초 소요

</aside>

- **응답 속도**: **808.1/sec → 1300.8/sec**로 **약 60.94%** 향상.
- **Consumer lag 시간**: **20분 → 1분 45초**로 **약 91.25%** 감소.

### 선착순 쿠폰 test - 쓰레드 1000, Ramp-up Period 1, Loop count 13 → 13000개 기준

- 최종 개선 된 선착순 쿠폰,ThroughPut 1076.6/sec, Consumer lag(23:39:00 ~ 23:39:30) 30초 소요
    
    ### ThroughPut 1076.6/sec
    
    ![스크린샷 2025-01-20 233930.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/d412fda6-85ec-49b3-abc8-7303a14b6005/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2025-01-20_233930.png)
    
    ### Response times ms
    
    ![스크린샷 2025-01-20 233955.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/6f3b60d2-4683-4471-85de-bd0e0ee02adc/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2025-01-20_233955.png)
    
    ### TPS
    
    ![스크린샷 2025-01-20 234008.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/12c68026-d255-4098-9519-7bb33153e948/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2025-01-20_234008.png)
    
    ### Consumer lag(23:39:00 ~ 23:39:30) 30초 소요
    
    ![스크린샷 2025-01-20 234030.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/83c75a39-3aba-4ba4-a792-7aefe4b07895/d8ab7594-4688-4475-ad96-91f4f36355a6/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7_2025-01-20_234030.png)
    

<aside>
💡

최대발급 수량 9950개, 13000개 발급요청 → 에러 23.46% 의도한 에러

</aside>

- **응답 속도**: **534.3/sec → 1076.6/sec**로 **약 101.47% 향상** (처리량이 약 **2배** 증가).
- **Consumer lag 시간**: **2분 45초 → 30초**로 **약 81.82% 감소**.

### 개선방법

- **수동 커밋, Kafka 설정 - 데이터 손실 및 중복 처리 문제를 방지**
    
    **데이터 일관성과 안정성을 보장하기 위해 Manual Commit 사용**
    
    - Kafka **Manual Commit 사용 -**  애플리케이션 레벨에서 수동 커밋을 구현해 **데이터 손실 및 중복 처리 문제를 방지**했습니다.
    - Consumer Lag를 모니터링하며 offset 커밋 시점을 설정 했습니다.
    
    **Auto-commit 설정시 데이터 손실 문제**
    
    - Auto-Commit 설정 시 Consumer 애플리케이션이 메시지를 처리하기 전에 강제 종료되거나 에러가 발생하면, 해당 오프셋이 이미 커밋된 상태로 기록됩니다.
    - Auto-Commit 설정 시재시작 시 Kafka는 다음 오프셋부터 읽기 시작하며, 커밋된 이전 메시지는 재처리하지 않습니다.
- **대량 메시지 처리를 위한 Batch Listener 활용**
    - Kafka Batch Listener를 설정하여 한 번의 `poll()` 호출로 여러 메시지를 가져와 일괄 처리(batch processing)를 수행
    - 이를 통해 단건 처리 대비 I/O 부하를 줄이고, DB와 Kafka 처리 성능을 최적화
- **Kafka 병렬 처리 및 Consumer 최적화**
    - **무제한 쿠폰 발급 API 파티션을 5개로 분리**하고, 각 파티션에 대해 1개의 Consumer가 처리하도록 구성하여 부하를 균등 분배
    - 주요 설정을 조정해 **Consumer Lag**를 줄이고, 처리 속도를 최적화
- **DB 성능 향상을 위한 Bulk Insert 도입**
    - 메시지를 DB에 개별적으로 저장하는 대신, **Batch Insert**를 사용해 데이터베이스 I/O 오버헤드 감소
    - 하나의 트랜잭션으로 여러 레코드를 삽입하면서 Commit 횟수를 줄이고 처리량을 크게 증가
    Throughput의 대폭적인 증가와 lag의 극단적인 감소는 **처리 병목의 완화**, **효율적인 리소스 사용**, 또는 **Consumer 병렬성 증가** 등의 최적화
- **LuaScript 사용해 빠른 응답속도 보장**
    - **동시성 제어와 성능을 동시에 보장:** 선착순 쿠폰 발급은 빠른 응답 속도와 정확한 처리가 중요합니다. LuaScript는 락 없이도 동시성 제어를 보장하므로 성능과 안정성 좋다.
    - Redis의 Lua Script는 서버 측에서 실행되므로 작업이 **원자적으로 처리되어** 데이터 무결성을 유지하며 동시에 응답 속도를 향상시킬 수 있었습니다.
    - Lua Script로 여러 단계의 작업을 하나의 스크립트로 작성해 **개별적으로 호출해야 하는 여러 서비스 로직을 하나로 통합했으며**, 코드 구조가 단순화되고 클린 코드 작성을 하는 좋은 점이 생겼습니다.

### 코드

- **BatchListener, 병렬처리 설정 코드**
    
    ```java
    @Bean
        public KafkaListenerContainerFactory<ConcurrentMessageListenerContainer<String, CouponIssueDto>>
        parallelKafkaListenerContainerFactory() {
            ConcurrentKafkaListenerContainerFactory<String, CouponIssueDto> factory =
                    new ConcurrentKafkaListenerContainerFactory<>();
            factory.setConsumerFactory(issueConsumerFactory());
            factory.setBatchListener(true);
            factory.getContainerProperties().setAckMode(ContainerProperties.AckMode.MANUAL);
            factory.setConcurrency(5);
    
            return factory;
        }
    ```
    
- **Kafka 설정 코드**
    
    ```java
    @Bean
        public ConsumerFactory<String, CouponIssueDto> issueConsumerFactory() {
            HashMap<String, Object> configConsumer = new HashMap<>();
            configConsumer.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
            configConsumer.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
            configConsumer.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, JsonDeserializer.class);
            configConsumer.put(ConsumerConfig.ENABLE_AUTO_COMMIT_CONFIG, false);
            configConsumer.put(ConsumerConfig.MAX_POLL_RECORDS_CONFIG, 500);
            configConsumer.put(ConsumerConfig.MAX_POLL_INTERVAL_MS_CONFIG, 300000);
    
            configConsumer.put(JsonDeserializer.TRUSTED_PACKAGES, "com.haot.coupon.application.dto");
    
            return new DefaultKafkaConsumerFactory<>(configConsumer,
                    new StringDeserializer(),
                    new JsonDeserializer<>(CouponIssueDto.class));
        }
    ```
    
- **Listener 코드**
    
    ### **Listener 코드, BatchListener의 장점을 살려 List로 받았다.**
    
    ```java
    @Override
        @KafkaListener(topics = "coupon-issue-unlimited",
                groupId = "coupon-user-unlimited",
                containerFactory = "parallelKafkaListenerContainerFactory")
        public void batchIssueUnlimitedCouponListener(List<CouponIssueDto> requests,
                                                      Acknowledgment acknowledgment) {
            batchCommit(requests, acknowledgment);
        }
    
        private void batchCommit(List<CouponIssueDto> requests, Acknowledgment acknowledgment){
            couponService.batchIssueCoupon(requests);
            acknowledgment.acknowledge();
        }
    ```
    
- **성능 최적화 코드**
    
    ### DB connection을 최대한 줄여 성능 최적화
    
    ```java
    userIdsByCouponId.forEach((couponId, value) -> {
    
                StreamSupport.stream(Iterables.partition(value, 100).spliterator(), false)
                        .forEach(userIds -> {
    
                            Set<String> alreadyIssuedUserIds = couponRepository.findUserIdHavingCoupon(couponId, userIds);
                            Set<String> hasToInsertUserIds = Sets.difference(new HashSet<>(userIds), alreadyIssuedUserIds);
    
                            List<UserCoupon> userCoupons = hasToInsertUserIds.stream()
                                    .map(userId -> userCouponMapper.toEntity(userId, couponId))
                                    .collect(toList());
    
                            userCouponRepository.saveAll(userCoupons);
                            couponRepository.increaseBatchIssuedQuantity(couponId, userCoupons.size());
                        });
            });
    ```
    

### 의사 결정 과정

### **1. 문제 정의: Consumer Lag으로 인한 응답 지연**

- **현상**: 메시지를 처리하는 Consumer의 속도가 느려, 응답과 데이터 저장 간의 간격이 발생.
- **영향**: "쿠폰 발급 후 내 쿠폰함에서 10분 뒤에야 확인 가능"한 상황은 **Critical한 사용자 경험 문제**로 판단.
- **목표**: Consumer Lag을 최소화하여 **실시간 응답 및 데이터 반영**을 보장.

---

### **2. 해결 방안 및 의사결정**

**2.1 Auto-Commit에서 수동 커밋으로 전환**

- **문제**: Auto-Commit 방식은 Consumer가 메시지를 처리하기 전에 **Offset을 커밋**하므로, 성능 최적화에 제약이 발생, **데이터 손실 및 중복 처리 문제 가능성**
- **결정**: **수동 커밋 방식**으로 전환

---

**2.2 BatchListener로 Batch 처리 도입**

- **문제**: 단건 메시지 처리 방식에서는 I/O가 과도하게 발생하여 성능 저하 이슈 병목 현상 발생
- **결정**: **BatchListener**를 사용하여 메시지를 묶어서 처리하도록 변경.
    - **효과**: 한 번에 다수의 메시지를 처리함으로써, Kafka와 DB 간의 I/O를 줄이고 **처리 속도 향상**.

---

**2.3 병렬 처리 및 분산 처리 적용**

- 무제한 쿠폰 발급의 경우, 메시지 순서 보장이 필수적이지 않다고 판단
- **결정**: **순서 보장이 필요 없는 작업은 병렬 처리**를 통해 성능 최적화.
    - **병렬 처리**: 멀티 스레드 및 파티션 기반의 **분산 처리**를 통해 처리량 증가
    - **효과**: Consumer가 병렬로 메시지를 처리하여 **Throughput을 대폭 향상**.

---

**2.4 동일한 쿠폰은 그룹화 처리**

- **문제**: 각각의 메시지를 개별적으로 처리하면 시간복잡도가 O(n)으로 증가, DB 부하가 가중됨.
- **결정**: 같은 쿠폰에 대한 작업은 그룹화하여 한꺼번에 처리.
    - **효과**: 불필요한 중복 연산 제거, DB 성능 최적화 및 처리 효율 증가.

---

**2.5 Bulk Insert로 DB I/O 최적화**

- **문제**: 개별 메시지를 처리하면서 발생하는 빈번한 DB I/O가 병목으로 작용.
- **결정**: **Bulk Insert**를 도입하여 한 번에 다수의 데이터를 삽입.
    - **효과**: DB I/O 횟수를 최소화하여 **트랜잭션 처리 속도 개선** 및 리소스 절약.

---

**2.6 Redis Lua Script로 로직 통합**

- **문제**: 멀티 쓰레드 환경에서 Redis 명령어를 순차적으로 처리하면 안정성과 응답 속도 저하.
- **결정**: Redis에서 **Lua Script**를 사용해 중복 체크, 수량 관리, 발급 로직을 통합.
    - **효과**:
        - **단일 Lua Script로 원자적 처리** 보장.
        - 네트워크 왕복 및 Redis 명령 실행 수를 줄여 **응답 속도 대폭 향상**.
        - 멀티 쓰레드 환경에서도 **데이터 정합성 유지**.

---

### **문제**: Consumer Lag으로 인한 실시간성 저하와 시스템 성능 문제.

1. **Throughput 개선**: 병렬 처리, Batch 처리, Bulk Insert를 통해 **처리 속도가  증가**.
2. **Consumer Lag 최소화**: 수동 커밋 및 성능 최적화를 통해 **실시간 응답** 제공.
3. **데이터 정합성 보장**: Redis Lua Script 활용으로 멀티 쓰레드 환경에서도 안정적인 처리.
4. **DB 부하 감소**: 그룹화 및 Bulk Insert로 DB 성능 최적화.
5. **사용자 경험 향상**: 쿠폰 발급 및 확인 간의 지연 문제 해결.

---

<aside>
💡

**결과**: **빠른 응답 시간 보장, 데이터 정합성 유지, 시스템 성능 최적화**를 달성.

</aside>