### 포인트 적립 과정

- 포인트 적립 요청
    
    ```json
    POST /api/v1/points/{pointId}/earn
    Authorization: Bearer jwt_token_string
    Content-Type: application/json
    
    {
        "points": 1000,
        "type": "EARN",
        "contextId": "RESERVATION-UUID"  // 적립 이유(예약 ID, 리뷰 ID, 회원가입 등)
    }
    ```
    
    - 성공 케이스
        
        
        | type | `EARN` |
        | --- | --- |
        | status | `PROCESSED` |
    - 롤백, 취소 케이스 시 요청
        - 포인트 상태 변경 API 호출
            
            
            |  |  | 롤백
            (적립 완료 후 다음 로직에서 실패) | 취소
            (적립을 호출하는 로직이 다 끝난 후
            - ex 예약 취소, 리뷰 삭제로 인한 적립 취소) | 취소에 대한 롤백 |
            | --- | --- | --- | --- | --- |
            | @PathVariable | `historyId` | 적립 성공 시 응답에 포함된`historyId` | 적립 성공 시 응답에 포함된`historyId` | 취소 성공 시 응답에 포함된 `historyId` |
            | @RequestBody | `contextId` | ROLLBACK 등 상태 변경의 이유 | CANCEL 등 상태 변경의 이유 | ROLLBACK 등 상태 변경의 이유 |
            |  | `status` | `ROLLBACK` | `PROCESSSED` | `ROLLBACK` |
            |  | `cancelType` | `null` | `CANCEL_EARN` | `null` |
            | @RequestHeader | `userId` |  |  |  |
            |  | `role` |  |  |  |

### 포인트 사용 과정

- 포인트 사용 요청
    
    ```json
    POST /api/v1/points/{pointId}/use
    Authorization: Bearer jwt_token_string
    Content-Type: application/json
    
    {
        "points": 1000,
        "type": "USE",
        "contextId": "RESERVATION-UUID"  // 필수 X - null or 사용 이유(예약 ID 등)
    }
    ```
    
    - 성공 케이스
        
        
        | type | `USE` |
        | --- | --- |
        | status | `PENDING` |
- 롤백, 취소 케이스 시 요청
    
    
    |  |  | 롤백
    (사용 완료 후 다음 로직에서 실패) | 취소
    (사용을 호출하는 로직이 다 끝난 후
    - ex 예약 취소로 인한 사용 취소) | 취소에 대한 롤백 |
    | --- | --- | --- | --- | --- |
    | @PathVariable | `historyId` | 사용 성공 시 응답에 포함된`historyId` | 사용 성공 시 응답에 포함된`historyId` | 취소 성공 시 응답에 포함된 `historyId` |
    | @RequestBody | `contextId` | ROLLBACK 등 상태 변경의 이유 | CANCEL 등 상태 변경의 이유 | ROLLBACK 등 상태 변경의 이유 |
    |  | `status` | `ROLLBACK` | `PROCESSSED` | `ROLLBACK` |
    |  | `cancelType` | `null` | `CANCEL_USE` | `null` |
    | @RequestHeader | `userId` |  |  |  |
    |  | `role` |  |  |  |

→ 상태가 `ROLLBACK` , `CANCELLED` 으로 변경된 데이터는 재롤백 불가

### `type` - `status` 가능 조합

| PointType | `EARN` | PointStatus | `PRENDING` |
| --- | --- | --- | --- |
|  | `USE` |  | `PROCESSED` |
|  | `CANCEL_EARN` |  | `ROLLBACK` |
|  | `CANCEL_USE` |  | `CANCELLED` |
|  | `EXPIRE` |  |  |

| 가능 조합 | PointType | PointStatus | USER 권한 |
| --- | --- | --- | --- |
| 적립 성공 | `EARN` | `PROCESSED` | O |
| 실패로 인한 적립 롤백 | `EARN` | `ROLLBACK` |  |
| 취소로 인한 적립 취소 | `EARN` | `CANCELLED` | O |
| 사용 대기 | `USE` | `PRENDING` |  |
| 사용 성공 | `USE` | `PROCESSED` | O |
| 사용 대기/성공 중 실패로 인한 롤백 | `USE` | `ROLLBACK` |  |
| 취소로 인한 사용 취소 | `USE` | `CANCELLED` | O |
| 취소로 인한 적립 취소 처리 성공 | `CANCEL_EARN` | `PROCESSED` | O |
| 취소로 인한 적립 취소 실패로 롤백 | `CANCEL_EARN` | `ROLLBACK` |  |
| 취소로 인한 사용 취소 처리 성공 | `CANCEL_USE` | `PROCESSED` | O |
| 취소로 인한 사용 취소 실패로 롤백 | `CANCEL_USE` | `ROLLBACK` |  |
| 만료 처리 성공 | `EXPIRE` | `PROCESSED` | O |