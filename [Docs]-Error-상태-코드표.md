<html>
<head></head>
<body>
  <h2>서비스 상태 코드표</h2>

  <details>
    <summary>공통 상태 코드표</summary>
    <table>
      <thead>
        <tr>
          <th>HttpStatus</th>
          <th>Code</th>
          <th>Message</th>
        </tr>
      </thead>
      <tbody>
        <tr><td>INTERNAL_SERVER_ERROR</td><td>0000</td><td>예기치 못한 오류가 발생했습니다.</td></tr>
        <tr><td>NOT_FOUND</td><td>0001</td><td>존재하지 않는 리소스입니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>0002</td><td>올바르지 않은 요청 값입니다.</td></tr>
        <tr><td>UNAUTHORIZED</td><td>0003</td><td>권한이 없는 요청입니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>0004</td><td>이미 삭제된 리소스입니다.</td></tr>
        <tr><td>FORBIDDEN</td><td>0005</td><td>인가되지 않는 요청입니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>0006</td><td>이미 존재하는 리소스입니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>0007</td><td>올바르지 않은 정렬 값입니다.</td></tr>
        <tr><td>NOT_FOUND</td><td>0008</td><td>존재하지 않는 검색 로그입니다.</td></tr>
      </tbody>
    </table>
  </details>

  <details>
    <summary>게이트웨이 서비스 상태 코드표</summary>
    <table>
      <thead>
        <tr>
          <th>HttpStatus</th>
          <th>Code</th>
          <th>Message</th>
        </tr>
      </thead>
      <tbody>
        <tr><td>UNAUTHORIZED</td><td>1002</td><td>요청에 인증 토큰이 유효하지 않습니다.</td></tr>
        <tr><td>UNAUTHORIZED</td><td>1003</td><td>유저 인증에 실패했습니다.</td></tr>
      </tbody>
    </table>
  </details>

  <details>
    <summary>유저 서비스 상태 코드표</summary>
    <table>
      <thead>
        <tr>
          <th>HttpStatus</th>
          <th>Code</th>
          <th>Message</th>
        </tr>
      </thead>
      <tbody>
        <tr><td>NOT_FOUND</td><td>3002</td><td>존재하지 않는 사용자입니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>3003</td><td>비밀번호가 일치하지 않습니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>3004</td><td>이미 해당 이메일에 대한 유저가 존재합니다.</td></tr>
      </tbody>
    </table>
  </details>

  <details>
    <summary>쿠폰 서비스 상태 코드표</summary>
    <table>
      <thead>
        <tr>
          <th>HttpStatus</th>
          <th>Error Code</th>
          <th>Message</th>
        </tr>
      </thead>
      <tbody>
        <tr><td>FORBIDDEN (403)</td><td>4001</td><td>유저 ID 가 일치하지 않습니다.</td></tr>
        <tr><td>BAD_REQUEST (400)</td><td>4002</td><td>할인율은 1 ~ 100 사이의 숫자여야 됩니다.</td></tr>
        <tr><td>BAD_REQUEST (400)</td><td>4003</td><td>reservationStatus NotMatch</td></tr>
        <tr><td>BAD_REQUEST (400)</td><td>4004</td><td>시작날짜와 만료 날짜가 최소 하루 이상 차이가 나야합니다.</td></tr>
        <tr><td>BAD_REQUEST (400)</td><td>4005</td><td>할인 정책은 하나만 적용할 수 있습니다.</td></tr>
        <tr><td>BAD_REQUEST (400)</td><td>4006</td><td>할인 정책이 맞지 않습니다.</td></tr>
        <tr><td>BAD_REQUEST (400)</td><td>4007</td><td>할인 금액 설정이 맞지 않거나 없습니다.</td></tr>
        <tr><td>BAD_REQUEST (400)</td><td>4008</td><td>할인 금액이 최소 사용 가능 금액을 초과합니다.</td></tr>
        <tr><td>BAD_REQUEST (400)</td><td>4009</td><td>할인 금액이 최대 사용 가능 금액을 초과합니다.</td></tr>
        <tr><td>BAD_REQUEST (400)</td><td>4010</td><td>쿠폰 최대 발급 수량이 정책에 맞지 않습니다.</td></tr>
        <tr><td>BAD_REQUEST (400)</td><td>4011</td><td>쿠폰 타입이 맞지 않습니다.</td></tr>
        <tr><td>NOT_FOUND (404)</td><td>4012</td><td>Coupon not found.</td></tr>
        <tr><td>CONFLICT (409)</td><td>4013</td><td>이미 있는 이벤트의 선착순 쿠폰입니다.</td></tr>
        <tr><td>CONFLICT (409)</td><td>4014</td><td>이 무제한 쿠폰을 쓰는 이벤트가 종료되지 않았습니다.</td></tr>
        <tr><td>NOT_FOUND (404)</td><td>4015</td><td>Event not found.</td></tr>
        <tr><td>BAD_REQUEST (400)</td><td>4016</td><td>이미 발급 된 쿠폰입니다.</td></tr>
        <tr><td>BAD_REQUEST (400)</td><td>4017</td><td>현재 이벤트가 시작하지 않았습니다.</td></tr>
        <tr><td>BAD_REQUEST (400)</td><td>4018</td><td>이벤트 상태가 맞지 않습니다.</td></tr>
        <tr><td>CONFLICT (409)</td><td>4019</td><td>현재 쿠폰을 사용할 수 없는 날짜입니다.</td></tr>
        <tr><td>BAD_REQUEST (400)</td><td>4020</td><td>쿠폰 사용에 부적합한 결제 금액입니다.</td></tr>
        <tr><td>BAD_REQUEST (400)</td><td>4021</td><td>이미 사용한 쿠폰입니다.</td></tr>
        <tr><td>CONFLICT (409)</td><td>4022</td><td>쿠폰이 사용 중이거나 만료되었거나 이미 선점된 상태입니다.</td></tr>
        <tr><td>NOT_FOUND (404)</td><td>4023</td><td>UserCoupon not found.</td></tr>
        <tr><td>NOT_FOUND (404)</td><td>4024</td><td>이벤트 수정 API 요청 시 적어도 하나의 필드를 제공해야 합니다.</td></tr>
        <tr><td>NOT_FOUND (404)</td><td>4025</td><td>ReservationCoupon not found.</td></tr>
        <tr><td>NOT_FOUND (404)</td><td>4026</td><td>선점된 쿠폰이 아닙니다.</td></tr>
        <tr><td>BAD_REQUEST (400)</td><td>4027</td><td>현재 날짜가 이벤트 만료 날짜 이후여서 이벤트 생성 불가 합니다.</td></tr>
        <tr><td>BAD_REQUEST (400)</td><td>4028</td><td>이벤트의 쿠폰과 파라미터의 쿠폰이 같지 않습니다.</td></tr>
        <tr><td>BAD_REQUEST (400)</td><td>4100</td><td>User 권한을 가진 사용자가 요청할 수 없는 파라미터 입니다.</td></tr>
        <tr><td>BAD_REQUEST (400)</td><td>4500</td><td>지원하지 않는 정렬 방식입니다.</td></tr>
        <tr><td>CONFLICT (409)</td><td>4900</td><td>이벤트가 이미 종료되었습니다.</td></tr>
        <tr><td>CONFLICT (409)</td><td>4910</td><td>쿠폰 재고 마감으로 인해 이벤트가 종료되었습니다.</td></tr>
      </tbody>
    </table>
  </details>

  <details>
    <summary>숙소 서비스 상태 코드표</summary>
    <table>
      <thead>
        <tr>
          <th>HttpStatus</th>
          <th>Code</th>
          <th>Message</th>
        </tr>
      </thead>
      <tbody>
        <tr><td colspan="3"><strong>5001: Lodge Error</strong></td></tr>
        <tr><td>NOT_FOUND</td><td>5001</td><td>일치하는 숙소 정보를 찾을 수 없습니다.</td></tr>
        <tr><td>NOT_FOUND</td><td>5002</td><td>일치하는 숙소 규칙 정보를 찾을 수 없습니다.</td></tr>
        <tr><td>CONFLICT</td><td>5003</td><td>같은 이름의 숙소가 이미 존재합니다.</td></tr>
        <tr><td colspan="3"><strong>5100: LodgeDate Error</strong></td></tr>
        <tr><td>NOT_FOUND</td><td>5100</td><td>일치하는 숙소 날짜를 찾을 수 없습니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>5101</td><td>시작 날짜는 현재 날짜 이후여야 합니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>5102</td><td>시작 날짜는 종료 날짜보다 이전이어야 합니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>5103</td><td>날짜 범위는 최소 30일 이상이어야 합니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>5104</td><td>날짜 범위는 최대 365일을 초과할 수 없습니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>5105</td><td>시작 날짜는 현재 날짜로부터 1년 이내여야 합니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>5106</td><td>해당 기간에 생성된 날짜가 이미 존재합니다.</td></tr>
        <tr><td>CONFLICT</td><td>5107</td><td>예약 불가능한 날짜가 존재합니다.</td></tr>
        <tr><td>CONFLICT</td><td>5107</td><td>이미 해당 상태로 변경된 날짜입니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>5108</td><td>상태 타입이 유효하지 않습니다.</td></tr>
        <tr><td>CONFLICT</td><td>5109</td><td>예약된 날짜는 삭제할 수 없습니다.</td></tr>
        <tr><td colspan="3"><strong>5500: Service Common</strong></td></tr>
        <tr><td>FORBIDDEN</td><td>5501</td><td>해당 숙소의 관리자만 접근 가능합니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>5500</td><td>지원하지 않는 정렬 방식입니다.</td></tr>
        <tr><td>INTERNAL_SERVER_ERROR</td><td>5502</td><td>이미지 업로드에 실패했습니다.</td></tr>
        <tr><td colspan="3"><strong>Redis Lock Error</strong></td></tr>
        <tr><td>CONFLICT</td><td>5503</td><td>현재 처리 중인 리소스가 있습니다. 잠시 후 다시 시도해주세요.</td></tr>
        <tr><td>INTERNAL_SERVER_ERROR</td><td>5504</td><td>Lock 획득 중 인터럽트가 발생했습니다.</td></tr>
        <tr><td>INTERNAL_SERVER_ERROR</td><td>5505</td><td>Lock 해제 중 문제가 발생했습니다.</td></tr>
      </tbody>
    </table>
  </details>

  <details>
    <summary>예약 서비스 상태 코드표</summary>
    <table>
      <thead>
        <tr>
          <th>HttpStatus</th>
          <th>Code</th>
          <th>Message</th>
        </tr>
      </thead>
      <tbody>
        <tr><td>OK</td><td>7001</td><td>API 요청에 성공했습니다.</td></tr>
        <tr><td>OK</td><td>7002</td><td>예약 상태 변경에 성공했습니다.</td></tr>
        <tr><td>OK</td><td>7003</td><td>예약 취소에 성공했습니다.</td></tr>
        <tr><td>NOT_FOUND</td><td>7100</td><td>예약 정보를 찾을 수 없습니다.</td></tr>
        <tr><td>FORBIDDEN</td><td>7101</td><td>본인의 예약 정보만 확인할 수 있습니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>7102</td><td>예약 상태를 변경할 수 없습니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>7103</td><td>숙소 응답이 유효하지 않습니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>7104</td><td>예약할 수 없는 날짜입니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>7105</td><td>제공된 취소 사유가 유효하지 않습니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>7106</td><td>결제 취소에 실패했습니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>7107</td><td>지원하지 않는 정렬 방식입니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>7200</td><td>Feign 클라이언트 호출 오류 발생:</td></tr>
        <tr><td>BAD_GATEWAY</td><td>7201</td><td>Gateway 오류 발생:</td></tr>
        <tr><td>INTERNAL_SERVER_ERROR</td><td>7202</td><td>예기치 못한 오류 발생:</td></tr>
        <tr><td>INTERNAL_SERVER_ERROR</td><td>7777</td><td>예상치 못한 오류가 발생했습니다.</td></tr>
      </tbody>
    </table>
  </details>

  <details>
    <summary>결제 서비스 상태 코드표</summary>
    <table>
      <thead>
        <tr>
          <th>HttpStatus</th>
          <th>Code</th>
          <th>Message</th>
        </tr>
      </thead>
      <tbody>
        <tr><td>NOT_FOUND</td><td>8001</td><td>결제 정보를 찾을 수 없습니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>8002</td><td>지원하지 않는 결제 방식입니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>8003</td><td>지원하지 않는 결제 상태입니다.</td></tr>
        <tr><td>INTERNAL_SERVER_ERROR</td><td>8004</td><td>외부 결제 시스템 호출이 실패했습니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>8005</td><td>결제 요청 금액과 실제 결제 금액이 일치하지 않습니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>8006</td><td>결제가 완료되지 않았습니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>8007</td><td>이미 처리된 결제입니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>8008</td><td>유저 ID가 일치하지 않습니다.</td></tr>
        <tr><td>SERVICE_UNAVAILABLE</td><td>8009</td><td>예약 서비스 호출에 실패하였습니다.</td></tr>
      </tbody>
    </table>
  </details>

  <details>
    <summary>포인트 서비스 상태 코드표</summary>
    <table>
      <thead>
        <tr>
          <th>HttpStatus</th>
          <th>Code</th>
          <th>Message</th>
        </tr>
      </thead>
      <tbody>
        <tr><td>NOT_FOUND</td><td>9001</td><td>포인트 정보를 찾을 수 없습니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>9002</td><td>포인트 잔액이 부족합니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>9003</td><td>지원하지 않는 포인트 형식입니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>9004</td><td>지원하지 않는 포인트 상태입니다.</td></tr>
        <tr><td>NOT_FOUND</td><td>9005</td><td>포인트 내역 정보를 찾을 수 없습니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>9006</td><td>이미 처리된 포인트입니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>9007</td><td>요청에 contextId 정보가 필요합니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>9008</td><td>현재 처리 중인 포인트가 있어 요청을 수행할 수 없습니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>9009</td><td>취소 포인트 형식만 입력 가능합니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>9010</td><td>ROLLBACK은 Type 요청이 불가능합니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>9011</td><td>지원하지 않는 포인트 상태 변경입니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>9013</td><td>EARN 상태에서는 CANCEL_EARN만 허용됩니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>9014</td><td>유저 ID가 일치하지 않습니다.</td></tr>
        <tr><td>BAD_REQUEST</td><td>9015</td><td>이미 Point가 존재하는 유저입니다.</td></tr>
      </tbody>
    </table>
  </details>

</body>
</html>
