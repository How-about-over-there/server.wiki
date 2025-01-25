### 🔆문제 상황

Consumer에서 역직렬화 할때 에러 발생

- 초반 config StringDeserializer 설정
    
    ```java
    HashMap<String, Object> configConsumer = new HashMap<>();
            configConsumer.put(ConsumerConfig.BOOTSTRAP_SERVERS_CONFIG, bootstrapServers);
            configConsumer.put(ConsumerConfig.KEY_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
            configConsumer.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, StringDeserializer.class);
    ```
    
- 초반 producer 코드
    
    ```java
    @Override
        public void sendIssuePriorityCoupon(String userId, CouponCustomerCreateRequest request) {
    
            kafkaTemplate.send(
                    MessageBuilder.withPayload(request)
                            .setHeader(KafkaHeaders.TOPIC, "coupon-issue-priority")
                            .setHeader("X-User-Id", userId)
                            .build())
    ```
    
- Listener에서 StringDeserializer 되어 있는 상태에서 객체로 받으니 역직렬화 에러 발생
    
    ```java
    @KafkaListener(topics = "coupon-issue-priority", groupId = "coupon-user")
    public void issuePriorityCouponListener(@RequestHeader("X-User-Id") String userId,
                                            CouponCustomerCreateRequest request) {
        log.info("userId : {}, request eventID  : {}, request CouponID : {}",
                 userId, request.getEventId(), request.getCouponId());
    }
    ```
    

---

### 🔆의사결정 중반부

- String 형식으로 받고 objectMapper.readvalue로 일단 해결된 코드
    
    ```java
    @KafkaListener(topics = "coupon-issue-priority", groupId = "coupon-user")
        public void issuePriorityCouponListener(@RequestHeader("X-User-Id") String userId, String message) throws JsonProcessingException {
    
            CouponCustomerCreateRequest request = objectMapper.readValue(message, CouponCustomerCreateRequest.class);
    
            log.info("userId : {}, request eventID  : {}, request CouponID : {}", userId, request.eventId(), request.couponId());
    ```
    

<aside>


💡그러나 BatchListener설정을 통해 List로 받으며 각 메시지를 개별적으로 `ObjectMapper`로 처리(`readValue`)하면 성능에 영향 확인.

특히 메시지가 많거나 메시지 처리량이 높은 경우, 각 메시지에 대해 반복적으로 JSON 직렬화/역직렬화를 수행하는 것은 **CPU와 메모리 리소스를 낭비하는 문제 발생**

Listener에서 → service를 호출할때 String형 메시지를 지속적으로 변환해 줘야 되는 문제 발생, 변환 시점도 문제

</aside>

- config 설정 변경, JsonDeserializer 객체 return
    
    ```java
    configConsumer.put(ConsumerConfig.VALUE_DESERIALIZER_CLASS_CONFIG, JsonDeserializer.class);
    configConsumer.put(JsonDeserializer.TRUSTED_PACKAGES, "com.haot.coupon.application.dto");
    return new DefaultKafkaConsumerFactory<>(
                    createConsumerConfig(),
                    new StringDeserializer(),
                    new JsonDeserializer<>(CouponIssueDto.class)
            );
    
    ```
    

---

### 🔆해결

- CouponIssueDto 객체 list로 받아 service 호출
    
    ```java
    @KafkaListener(topics = "coupon-issue-priority", groupId = "coupon-user-priority",
                containerFactory = "priorityKafkaListenerContainerFactory")
        public void issuePriorityCouponListener(List<CouponIssueDto> requests,
                                                Acknowledgment acknowledgment) {
            batchCommit(requests, acknowledgment);
        }
    ```
    

<aside>


💡같은 Service에서 무제한 쿠폰 발급, 선착순 쿠폰 발급 API에서 사용되는 데이터가 같기에 객체로 받아 사용했습니다.

**CPU와 메모리 리소스를 낭비하는 문제 해결, 필요없는** throws JsonProcessingException 삭제

</aside>