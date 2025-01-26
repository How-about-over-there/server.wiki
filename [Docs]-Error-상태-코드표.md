- Common Error 코드표
    
    |**HttpStatus**|**Code**|**Message**|
    |---|---|---|
    |`INTERNAL_SERVER_ERROR`|0000|예기치 못한 오류가 발생했습니다.|
    |`NOT_FOUND`|0001|존재하지 않는 리소스입니다.|
    |`BAD_REQUEST`|0002|올바르지 않은 요청 값입니다.|
    |`UNAUTHORIZED`|0003|권한이 없는 요청입니다.|
    |`BAD_REQUEST`|0004|이미 삭제된 리소스입니다.|
    |`FORBIDDEN`|0005|인가되지 않는 요청입니다.|
    |`BAD_REQUEST`|0006|이미 존재하는 리소스입니다.|
    |`BAD_REQUEST`|0007|올바르지 않은 정렬 값입니다.|
    |`NOT_FOUND`|0008|존재하지 않는 검색 로그입니다.|
    
- Gateway 서비스 상태 코드표
    
    |**HttpStatus**|**Code**|**Message**|
    |---|---|---|
    |`UNAUTHORIZED`|1002|요청에 인증 토큰이 유효하지 않습니다.|
    |`UNAUTHORIZED`|1003|유저 인증에 실패했습니다.|
    
- 예약 서비스 상태 코드표
    
    |**HttpStatus**|**Code**|**Message**|
    |---|---|---|
    |OK (200)|7001|API 요청에 성공했습니다.|
    |OK (200)|7002|예약 상태 변경에 성공했습니다.|
    |OK (200)|7003|예약 취소에 성공했습니다.|
    |NOT_FOUND (404)|7100|예약 정보를 찾을 수 없습니다.|
    |FORBIDDEN (403)|7101|본인의 예약 정보만 확인할 수 있습니다.|
    |BAD_REQUEST (400)|7102|예약 상태를 변경할 수 없습니다.|
    |BAD_REQUEST (400)|7103|숙소 응답이 유효하지 않습니다.|
    |BAD_REQUEST (400)|7104|예약할 수 없는 날짜입니다.|
    |BAD_REQUEST (400)|7105|제공된 취소 사유가 유효하지 않습니다.|
    |BAD_REQUEST (400)|7106|결제 취소에 실패했습니다.|
    |BAD_REQUEST (400)|7107|지원하지 않는 정렬 방식입니다.|
    |BAD_REQUEST (400)|7200|Feign 클라이언트 호출 오류 발생:|
    |BAD_GATEWAY (502)|7201|Gateway 오류 발생:|
    |INTERNAL_SERVER_ERROR (500)|7202|예기치 못한 오류 발생:|
    |INTERNAL_SERVER_ERROR (500)|7777|예상치 못한 오류가 발생했습니다.|
    
- Lodge 서비스 상태 코드표
    
    |**HttpStatus**|**Code**|**Message**|
    |---|---|---|
    |**5001: Lodge Error**|||
    |`NOT_FOUN`|5001|일치하는 숙소 정보를 찾을 수 없습니다.|
    |`NOT_FOUND`|5002|일치하는 숙소 규칙 정보를 찾을 수 없습니다.|
    |`CONFLICT`|5003|같은 이름의 숙소가 이미 존재합니다.|
    |**5100: LodgeDate Error**|||
    |`NOT_FOUND`|5100|일치하는 숙소 날짜를 찾을 수 없습니다.|
    |`BAD_REQUEST`|5101|시작 날짜는 현재 날짜 이후여야 합니다.|
    |`BAD_REQUEST`|5102|시작 날짜는 종료 날짜보다 이전이어야 합니다.|
    |`BAD_REQUEST`|5103|날짜 범위는 최소 30일 이상이어야 합니다.|
    |`BAD_REQUEST`|5104|날짜 범위는 최대 365일을 초과할 수 없습니다.|
    |`BAD_REQUEST`|5105|시작 날짜는 현재 날짜로부터 1년 이내여야 합니다.|
    |`BAD_REQUEST`|5106|해당 기간에 생성된 날짜가 이미 존재합니다.|
    |`CONFLICT`|5107|예약 불가능한 날짜가 존재합니다.|
    |`CONFLICT`|5107|이미 해당 상태로 변경된 날짜입니다.|
    |`BAD_REQUEST`|5105|상태 타입이 유효하지 않습니다.|
    |`CONFLICT`|5106|예약된 날짜는 삭제할 수 없습니다.|
    |**5500: Service Common**|||
    |`FORBIDDEN`|5501|해당 숙소의 관리자만 접근 가능합니다.|
    |`BAD_REQUEST`|5500|지원하지 않는 정렬 방식입니다.|
    |`INTERNAL_SERVER_ERROR`|5502|이미지 업로드에 실패했습니다.|
    |**Redis Lock Error**|||
    |`CONFLICT`|5503|현재 처리 중인 리소스가 있습니다. 잠시 후 다시 시도해주세요.|
    |`INTERNAL_SERVER_ERROR`|5504|Lock 획득 중 인터럽트가 발생했습니다.|
    |`INTERNAL_SERVER_ERROR`|5505|Lock 해제 중 문제가 발생했습니다.|
    
- 결제 서비스 상태 코드표
    
    |**HttpStatus**|**Code**|**Message**|
    |---|---|---|
    |`NOT_FOUND`|8001|결제 정보를 찾을 수 없습니다.|
    |`BAD_REQUEST`|8002|지원하지 않는 결제 방식입니다.|
    |`BAD_REQUEST`|8003|지원하지 않는 결제 상태입니다.|
    |`INTERNAL_SERVER_ERROR`|8004|외부 결제 시스템 호출이 실패했습니다.|
    |`BAD_REQUEST`|8005|결제 요청 금액과 실제 결제 금액이 일치하지 않습니다.|
    |`BAD_REQUEST`|8006|결제가 완료되지 않았습니다.|
    |`BAD_REQUEST`|8007|이미 처리된 결제입니다.|
    |`BAD_REQUEST`|8008|유저 ID 가 일치하지 않습니다.|
    |`SERVICE_UNAVAILABLE`|8009|예약 서비스 호출에 실패하였습니다.|
    
- 포인트 서비스 상태 코드표
    
    |**HttpStatus**|Code|Message|
    |---|---|---|
    |`NOT_FOUND`|9001|포인트 정보를 찾을 수 없습니다.|
    |`BAD_REQUEST`|9002|포인트 잔액이 부족합니다.|
    |`BAD_REQUEST`|9003|지원하지 않는 포인트 형식입니다.|
    |`BAD_REQUEST`|9004|지원하지 않는 포인트 상태입니다.|
    |`NOT_FOUND`|9005|포인트 내역 정보를 찾을 수 없습니다.|
    |`BAD_REQUEST`|9006|이미 처리된 포인트 입니다.|
    |`BAD_REQUEST`|9007|요청에 contextId 정보가 필요합니다.|
    |`BAD_REQUEST`|9008|현재 처리 중인 포인트가 있어 요청을 수행할 수 없습니다.|
    |`BAD_REQUEST`|9009|취소 포인트 형식만 입력 가능합니다.|
    |`BAD_REQUEST`|9010|ROLLBACK 은 Type 요청이 불가능합니다.|
    |`BAD_REQUEST`|9011|지원하지 않는 포인트 상태 변경입니다.|
    |`BAD_REQUEST`|9013|EARN 상태에서는 CANCEL_EARN 만 허용됩니다.|
    |`BAD_REQUEST`|9014|유저 ID 가 일치하지 않습니다.|
    |`BAD_REQUEST`|9015|이미 Point 가 존재하는 유저입니다.|
    
- 유저 서비스 상태 코드표
    
    |HTTP Status|**Code**|**Message**|
    |---|---|---|
    |`NOT_FOUND`|3002|존재하지 않는 사용자입니다.|
    |`BAD_REQUEST`|3003|비밀번호가 일치하지 않습니다.|
    |`BAD_REQUEST`|3004|이미 해당 이메일에 대한 유저가 존재합니다.|
    
- 쿠폰 서비스 에러 코드표
    
    |**HttpStatus**|**Error Code**|**Message**|
    |---|---|---|
    |**FORBIDDEN (403)**|4001|유저 ID 가 일치하지 않습니다.|
    |**BAD_REQUEST (400)**|4002|할인율은 1 ~ 100 사이의 숫자여야 됩니다.|
    |**BAD_REQUEST (400)**|4003|reservationStatus NotMatch|
    |**BAD_REQUEST (400)**|4004|시작날짜와 만료 날짜가 최소 하루이상 차이가 나야합니다.|
    |**BAD_REQUEST (400)**|4005|할인 정책은 하나만 적용할 수 있습니다.|
    |**BAD_REQUEST (400)**|4006|할인 정책이 맞지 않습니다.|
    |**BAD_REQUEST (400)**|4007|할인 금액 설정이 맞지 않거나 없습니다.|
    |**BAD_REQUEST (400)**|4008|할인 금액이 최소 사용 가능 금액을 초과합니다.|
    |**BAD_REQUEST (400)**|4009|할인 금액이 최대 사용 가능 금액을 초과합니다.|
    |**BAD_REQUEST (400)**|4010|쿠폰 최대 발급 수량이 정책에 맞지 않습니다.|
    |**BAD_REQUEST (400)**|4011|쿠폰 타입이 맞지 않습니다.|
    |**NOT_FOUND (404)**|4012|Coupon not found.|
    |**CONFLICT (409)**|4013|이미 있는 이벤트의 선착순 쿠폰입니다.|
    |**CONFLICT (409)**|4014|이 무제한 쿠폰을 쓰는 이벤트가 종료되지 않았습니다.|
    |**NOT_FOUND (404)**|4015|Event not found.|
    |**BAD_REQUEST (400)**|4016|이미 발급 된 쿠폰입니다.|
    |**BAD_REQUEST (400)**|4017|현재 이벤트가 시작하지 않았습니다.|
    |**BAD_REQUEST (400)**|4018|이벤트 상태가 맞지 않습니다.|
    |**CONFLICT (409)**|4019|현재 쿠폰을 사용할 수 없는 날짜입니다.|
    |**BAD_REQUEST (400)**|4020|쿠폰 사용에 부적합한 결제 금액입니다.|
    |**BAD_REQUEST (400)**|4021|이미 사용한 쿠폰입니다.|
    |**CONFLICT (409)**|4022|쿠폰이 사용 중이거나 만료되었거나 이미 선점된 상태입니다.|
    |**NOT_FOUND (404)**|4023|UserCoupon not found.|
    |**NOT_FOUND (404)**|4024|이벤트 수정 API 요청시 적어도 하나의 필드를 제공해야 합니다.|
    |**NOT_FOUND (404)**|4025|ReservationCoupon not found.|
    |**NOT_FOUND (404)**|4026|선점된 쿠폰이 아닙니다.|
    |**BAD_REQUEST (400)**|4027|현재 날짜가 이벤트 만료날짜 이후여서 이벤트 생성 불가 합니다.|
    |**BAD_REQUEST (400)**|4028|이벤트의 쿠폰과 파라미터의 쿠폰이 같지 않습니다.|
    |**BAD_REQUEST (400)**|4100|User 권한을 가진 사용자가 요청 할 수 없는 파라미터 입니다.|
    |**BAD_REQUEST (400)**|4500|지원하지 않는 정렬 방식입니다.|
    |**CONFLICT (409)**|4900|이벤트가 이미 종료되었습니다.|
    |**CONFLICT (409)**|4910|쿠폰 재고 마감으로 인해 이벤트가 종료되었습니다.|
    
- 리뷰 서비스 상태 코드표
    
    |**HttpStatus**|**Error Code**|**Message**|
    |---|---|---|
    |**OK (200)**|6001|리뷰가 성공적으로 수정 되었습니다.|
    |**OK (200)**|6002|리뷰가 성공적으로 삭제 되었습니다.|
    |**NOT_FOUND (404)**|6101|리뷰를 찾을 수 없습니다.|
    |**FORBIDDEN (403)**|6102|접근이 거부되었습니다.|
    |**BAD_REQUEST (400)**|6103|지원하지 않는 정렬 방식입니다.|
    |**INTERNAL_SERVER_ERROR (500)**|6104|이미지 업로드에 실패했습니다.|