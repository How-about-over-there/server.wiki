### 🔆문제상황

- 초반 Listener 코드
    
    ```java
    @KafkaListener(topics = "coupon-event-end", groupId = "coupon-event-error")
    public void eventErrorListener(String message){
    
       // Front 개발자가 front db에 저장을 한다는 가정, 이벤트 종료 처리해달라는 메시지를 받았다는 가정, 요청을 줄이기 위한 consumer
       [log.info](http://log.info/)("Received Message: {}", message);
    
       String[] messageArr = message.split(" ");
    
       EventStatus status = EventStatus.checkEventStatus(messageArr[0]);
    
       try{
         couponService.updateEndEventStatus(messageArr[1], status);
       }catch(CustomCouponException ex){
         log.error("{} ,eventId : {}", ex.resCode.getMessage(), messageArr[1]);
         return;
       }
    
       // 원래 front로 보내는 용도로 쓰이는 곳
       switch (status){
         case EXPIRED -> [log.info](http://log.info/)("eventId : {}, 이벤트 종료.", messageArr[1]);
         case OUT_OF_STOCK -> [log.info](http://log.info/)("eventId : {}, 쿠폰 재고 소진으로 인한 이벤트 종료.", messageArr[1]);
         case MANUALLY_CLOSED -> [log.info](http://log.info/)("eventId : {}, 관리자에 의한 이벤트 강제 종료.", messageArr[1]);
       }
    
    }
  
    ```
    

초기 쿠폰 서비스 설계 시, **promotion**이 종료되었을 때 프론트엔드와의 상호작용을 통해 더 이상 요청이 들어오지 않도록 제한하는 방식이 필요했습니다. 

FrontEnd에서 **Redis**에 eventId를 저장을 해 제한 정보를 관리하는 과정으로 가정했습니다.

그러나 현재 서비스에는 프론트엔드가 없기 때문에, 프론트로 데이터를 보내 요청을 제한하는 대신, 해당 로직을 로그 출력으로 대체하기로 결정했습니다. 이 과정에서 몇 가지 문제점이 발생했습니다.

### 🔆문제점

1. **BatchListener 사용으로 인한 로그 출력 시점 문제**
    - 기존에는 개별 Consumer에서 직렬화된 데이터를 처리할 때마다 로그를 출력할 수 있었습니다.
    - 그러나 BatchListener로 변경되면서, 로그를 출력할 정확한 시점이 애매해졌습니다. 이는 여러 이벤트를 묶어 처리하는 BatchListener의 특성 때문입니다.
2. **수동 커밋과 로그 출력의 부조화**
    - 수동 커밋 방식을 적용하고, 각 데이터를 처리하면서 로그를 출력하는 방식을 고려했으나, 이는 코드의 가독성과 유지보수성을 저하시킬 우려가 있었습니다.

---

### 🔆의사 결정

- **TransactionSynchronizationAdapter deprecated issue**
    
    ```java
    TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronizationAdapter() {
                @Override
                public void afterCommit() {
    	            ...
                }
              }
    ```
    

<aside>


💡원래 사용하려고 했던 TransactionSynchronizationAdapter가 Spring 5.3에서 **deprecated**되었다고 해 다른 객체를 사용하려고 찾아보았습니다.

</aside>

### 🔆대체 방안

- TransactionSynchronization 객체 사용 → `TransactionSynchronization` 인터페이스 람다 작성
    
    ```java
    TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
        @Override
        public void afterCommit() {
            // After commit logic
        }
    });
    ```
    
- ** `TransactionSynchronizationManager`와 사용자 정의 클래스**
    
    **장점:**
    
    - 복잡한 트랜잭션 로직을 처리하기 적합
    
    ---
    
    **단점:**
    
    - 간단한 작업에는 다소 무거워 오버 엔지니어링일듯
    
    여러 이벤트를 처리하거나 복잡한 로직이 있다면, `TransactionSynchronization`을 구현하는 사용자 정의 클래스를 별도로 정의 가능하다고 함.
    
- **Spring Events 사용**
    
    **장점:**
    
    - 모듈화된 방식으로 트랜잭션 상태를 기반으로 이벤트 핸들링 가능
    
    ---
    
    **단점:**
    
    - 추가적인 이벤트 클래스와 설정이 필요
    
    ---
    
    Spring의 트랜잭션 이벤트 리스너를 사용하여 `afterCommit`과 유사한 동작을 수행할 수 있습니다.
    
    **`@TransactionalEventListener`**:
    
    - Spring의 이벤트 기반 접근 방식으로 트랜잭션 커밋 후 이벤트를 처리합니다.
    - 트랜잭션이 성공적으로 커밋된 후 호출되도록 보장됩니다.
    
    ```java
    @Component
    public class TransactionEventListener {
    
        @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
        public void handleAfterCommit(CustomEvent event) {
            log.info("Transaction committed, handling event: {}", event);
        }
    }
    ```
    

### 🔆해결

### TransactionSynchronizationManager의 afterCommit으로 해결

- 해결 코드
    
    ```java
    TransactionSynchronizationManager.registerSynchronization(new TransactionSynchronization() {
                @Override
                public void afterCommit() {
                    updatedEventLogs.forEach((status, eventIds) -> {
                        if (!eventIds.isEmpty()) {
                            log.info("Send To front DB Updated events & status {}: {}", status, eventIds);
                        }
                    });
                }
            });
    ```
    
- Loki에서 log 찍히는 것 체크
    
   ![image (2)](https://github.com/user-attachments/assets/b6fc4037-8fcf-49e9-bdf4-798b7d60b396)
    

### 멀티 쓰레드 환경에서 안전한 객체 사용

- ConcurrentHashMap, CopyOnWriteArrayList 사용으로 멀티 쓰레드 환경에서 안전하게 끔 만들었다.
    
    ```jsx
    Map<EventStatus, List<String>> updatedEventLogs = new ConcurrentHashMap<>();
    
    updatedEventLogs.computeIfAbsent(eventStatus, k -> new CopyOnWriteArrayList<>())
                                        .addAll(notClosedEventIds);
    ```
    

### 💡결론

**트랜잭션 종료 시점을 활용**

- 데이터가 DB에 영속화된 이후 로그를 출력해야 한다는 요구사항을 만족시키기 위해, 트랜잭션이 성공적으로 커밋된 후에 로그를 출력하도록 설계했습니다.
- 트랜잭션 커밋 이후에만 로그가 출력되도록 보장하여 데이터 일관성을 유지.
- 기존의 수동 커밋과 반복적인 로그 출력 코드를 제거하여 코드 가독성과 유지보수성을 향상.

프론트엔드가 없는 환경에서 **promotion(이벤트) 종료 시점**을 효과적으로 관리하기 위해, 트랜잭션 종료 후 로직을 수행하도록 설계한 사례입니다. 

이 과정에서 로그를 활용해 요청 제한 기능을 구현했으며, TransactionSynchronization를 활용해 트랜잭션 상태와 로그 출력 시점을 정확히 일치시켰습니다.

<aside>


💡이 접근 방식은 향후 프론트 엔드와 연동되는 시스템으로 확장하더라도, 기본적인 설계와 구현에 큰 변화 없이 재 사용될 수 있는 유연성을 제공할 수 있을 것 같습니다.

</aside>