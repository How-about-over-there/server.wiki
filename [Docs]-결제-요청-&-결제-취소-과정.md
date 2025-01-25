### 결제 요청

- 결제 생성 요청 → 결제 페이지 → 결제 확인
    1. 예약 생성에서 결제 생성 요청(숙소, 쿠폰, 포인트에 대한 유효성 검사가 완료된 후)
        
        ```java
        POST /api/v1/payments
        Authorization: Bearer jwt_token_string
        Content-Type: application/json
        
        {
          "userId": "USER-UUID",
          "reservationId": "RESERVATION-UUID",
          "price": 100000,
          "method": "CARD"
        }
        ```
        
    2. 예약 생성의 응답에 결제 페이지 URL 반환
    3. 브라우저에서 결제 페이지 접속하여 결제 진행 → 결제 완료되면 결제 확인 API 호출
        
        ```jsx
        await fetch(`/api/v1/payments/${paymentId}/complete`, {
                            method: "POST",
                            headers: { "Content-Type": "application/json" }
                        });
        ```
        
        1. 예약 상태 변경 API 호출하여 결제 완료 상태 전달
            
            
            | @PathVariable | `reservationId` |  |
            | --- | --- | --- |
            | @RequestBody | `paymentId` |  |
            |  | `status` | `COMPLETED` |
            | @RequestHeader | `userId` |  |
            |  | `role` |  |
    4. 포트원 API 를 통해 결제 상태 확인 후 예약 상태 변경 API 호출
        
        
        |  |  | 결제 성공 | 결제 실패 |
        | --- | --- | --- | --- |
        | 결제 상태 |  | `PAID` | `PAID` 외 나머지 |
        | @PathVariable | `reservationId` |  |  |
        | @RequestBody | `paymentId` |  |  |
        |  | `status` | `COMPLETED` | `CANCELED` |
        | @RequestHeader | `userId` |  |  |
        |  | `role` |  |  |

### 결제 취소

1. 예약 취소에서 결제 취소 요청
    
    ```json
    POST /api/v1/payments/{paymentId}/cancel
    Authorization: Bearer jwt_token_string
    Content-Type: application/json
    
    {
      "reason": "단순 변심"
    }
    ```
    
2. 포트원 API 를 통해 결제 취소 후 상태 확인
    
    
    |  | 결제 취소 요청 | 결제 취소 성공 | 결제 취소 실패 |
    | --- | --- | --- | --- |
    | 취소 상태 | `CANCELLED_REQUESTED` | `SUCCESS`  | 그 외 나머지 |

→ 결제는 한 번 취소되면 롤백될 수 없음

→ 예약 취소 흐름에서 결제 취소 성공 후 다른 서비스 호출 과정에서 실패하더라도 결제 취소는 롤백 불가