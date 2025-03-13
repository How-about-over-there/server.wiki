## **💦 배경**

### 기존 **QueryDSL 구현 방식 및 한계**

1. **파라미터 기반 구현**
    - QueryDSL 을 사용하여 아래와 같은 파라미터로 포인트 내역 조회 및 검색 구현:
        - `userId`: 사용자 ID
        - `type`: 포인트 타입 (예: 적립, 사용, 만료 등)
        - `status`: 포인트 상태 (예: `PROCESSED`, `CANCELLED` 등)
        - `minPoint`, `maxPoint`: 최소/최대 포인트 범위
        - `start`, `end`: 기간 조건
2. **QueryDSL 기존 방식의 한계**
    - **여러 조건의 중복 처리**: 특정 파라미터(`type`, `status`)에 여러 값을 넣어 동적 조건을 처리
    - **복잡성 증가**: 다양한 조합으로 인해 쿼리 조건이 복잡하고, 사용자가 자주 조회하는 데이터도 매번 DB 에서 조회
    - **비효율적 요청**: 자주 조회되는 패턴임에도 DB 접근 빈도가 높아 성능 문제가 발생할 가능성 존재

---

### 개선 시도: `isEarn`, `isUse`, `isUser` 도입

1. **적립/사용 조건 구분(`isEarn`, `isUse`)**
    - QueryDSL 조건을 단순화하기 위해 `isEarn`과 `isUse` 필터를 추가:
        
        ```java
        private BooleanExpression filterEarnOrUse(Boolean isEarn, Boolean isUse) {
            if (Boolean.TRUE.equals(isEarn)) {
                return pointHistory.type.in(PointType.EARN, PointType.CANCEL_USE);
            }
            if (Boolean.TRUE.equals(isUse)) {
                return pointHistory.type.in(PointType.USE, PointType.CANCEL_EARN, PointType.EXPIRE);
            }
            return null;
        }
        ```
        
    - 이를 통해 적립/사용 내역을 명확히 분리하여 처리
2. **사용자 필터 조건 추가(`isUser`)**
    - 사용자에게 실제로 보여줄 데이터만 조회하도록 `isUser` 조건 추가:
        
        ```java
        private BooleanExpression filterUser(Boolean isUser) {
            if (Boolean.TRUE.equals(isUser)) {
                return pointHistory.status.in(PointStatus.PROCESSED, PointStatus.CANCELLED);
            }
            return null;
        }
        ```
        
3. **한계**
    - 파라미터는 간소화되었지만, **쿼리 조건의 수는 여전히 동일**
    - 자주 조회되는 조건(사용, 적립, 만료) 데이터도 매번 DB 에서 직접 조회하므로 근본적인 성능 문제는 해결되지 않음

‼️ 사용자가 주로 확인하는 포인트 내역은 **사용, 적립, 만료 조건**에 집중된다고 판단

## **🚨 문제 정의**

1. **DB 접근 빈도 증가:** 자주 조회되는 조건에도 매번 DB를 호출해 부하가 커질 가능성
2. **응답 속도 문제:** 조건이 복잡할수록 조회 속도가 느려질 가능성
3. **트래픽 증가 시 성능 저하 우려:** 트래픽이 많아지면 DB 병목 현상이 발생할 가능성

## **✨ Redis 도입의 목표**

1. **조회 성능 최적화:** 자주 조회되는 데이터를 Redis 에 캐싱하여 DB 접근을 최소화
2. **응답 속도 개선:** Redis에서 데이터를 직접 필터링 후 응답 반환
3. **시스템 부하 감소:** 트래픽 증가에도 안정적으로 동작할 수 있도록 DB 부하를 Redis 로 분산

## **🔆 대안 검토**

**1. QueryDSL 쿼리 최적화**

- **방법**: DB 인덱스 추가, 조건 간소화 등으로 쿼리 성능을 향상
- **장점**: 기존 구조 변경 없이 적용 가능
- **단점**: DB 호출 자체를 줄이지 못하며, 캐싱만큼의 성능 개선은 어려움

**2. Redis를 활용한 캐싱 도입**

- **방법**: 포인트 내역을 Redis 에 캐싱하고, 자주 조회되는 조건(사용/적립/만료)에 대해 Redis 에서 필터링
- **장점**:
    - 조회 속도 대폭 개선
    - DB 접근 빈도 감소로 시스템 부하 최소화
    - Redis 의 TTL(Time To Live)로 데이터 유효성 관리 가능
- **단점**: Redis 설정 및 캐싱 갱신 로직 추가 필요

**➡︎ 결론**: Redis 가 성능, 확장성, 관리 용이성 면에서 가장 적합

## **🍎 Redis 적용 설계**

**1. 캐싱 대상 데이터**

- 사용자별 포인트 내역 중 `PROCESSED`와 `CANCELLED` 상태 데이터를 Redis 에 캐싱
- 사용/적립/만료 조건별 데이터를 빠르게 필터링 가능하도록 저장

**2. 데이터 구조**

- **Redis Key**: 사용자 ID를 기반으로 고유 키 생성 (예: `userPointHistories:{userId} ~`)
- **Redis Value**: 포인트 내역 데이터를 JSON 형식으로 저장

**3. 필터링 로직**

- 사용자 요청 조건(사용/적립/만료)에 따라:
    - Redis 에서 데이터 필터링 처리
    - 필터링 결과를 정렬 및 페이징하여 응답

**4. TTL 및 캐시 동기화 전략**

- TTL (Time To Live) 설정하여 오래된 데이터를 자동으로 제거하여 최신 상태 유지
- DB 업데이트 시 Redis 캐시 삭제하고, 데이터 요청 시 캐시 자동 갱신되도록 하여 데이터 불일치 방지

## **💭 도입 후 기대 효과**

**1. 성능 개선**

- DB 접근 없이 Redis 에서 데이터를 바로 조회하여 속도 향상

**2. 응답 속도 단축**

- 자주 조회되는 조건을 캐싱해 요청 응답 시간을 대폭 단축

**3. DB 부하 감소**

- 자주 조회되는 데이터를 Redis에서 처리하여 DB 호출 빈도를 줄임

**4. 확장성 증가**

- 트래픽 증가 시에도 Redis가 효율적으로 데이터를 제공하여 안정적 운영 가능

## **⚡️ 적용 후 성능 비교**

**기존 방식(QueryDSL)**

- 데이터베이스 접근이 빈번하며, 조건이 복잡할수록 응답 시간이 증가
- 트래픽이 증가하면 DB 병목 발생 가능

**Redis 도입 후**

- Hibernate Query Log 분석 결과, 초기 1회 DB 조회 후 DB 접근 X -> DB 쿼리 실행 횟수 90% 감소
- Redis 에서 데이터를 캐싱하고, 자주 조회되는 조건을 처리해 응답 속도 개선
- 트래픽 증가에도 안정적으로 작동 가능

## **✏️ 향후 계획**

**1. 모니터링 및 최적화**
- Redis 캐시 적중률(Cache Hit Ratio) 모니터링
- TTL 정책 검증 및 조정

**2. JMeter 를 활용한 Redis 부하 테스트**
- 예상 트래픽 수준에서 Redis의 성능 테스트 및 최적화