<html>
<head></head>
<body>
  <h2>1. 코드 컨벤션</h2>
  
  <h3>1.1 패키지 구조 규칙</h3>
  <details>
    <summary>패키지 구조 예시</summary>
    <pre><code class="language-java">
├── ReservationApplication.java
├── application
│   ├── dto
│   │   ├── request
│   │   │   ├── ReservationCreateRequest.java
│   │   └── response
│   │       └── ReservationGetResponse.java
│   └── service
│       ├── ReservationService.java
│       └── ReservationServiceImpl.java
├── common
│   ├── exceptions
│   │   ├── ReservationException.java
│   │   └── handler
│   │       └── GlobalExceptionHandler.java
│   └── response
│       ├── ApiResponse.java
│       └── enums
│           └── ErrorCode.java
├── domain
│   ├── model
│   │   ├── Reservation.java
│   ├── repository
│   │   └── ReservationRepository.java
│   └── utils
│       └── QuerydslSortUtils.java
├── infrastructure
│   ├── client
│   │   ├── CouponClient.java
│   ├── config
│   │   ├── QueryDslConfig.java
│   │   ├── SwaggerConfig.java
│   ├── dto
│   │   ├── coupon
│   │   │   ├── FeignConfirmReservationRequest.java
│   │   │   ├── FeignVerifyRequest.java
│   │   │   └── ReservationVerifyResponse.java
│   └── repository
│       ├── ReservationCustomRepository.java
│       └── ReservationCustomRepositoryImpl.java
└── presentation
    ├── controller
    │   └── ReservationController.java
    └── docs
        └── ReservationControllerDocs.java
    </code></pre>
  </details>
  
  <h3>1.2 네이밍 규칙</h3>
  <ul>
    <li><strong>Entity 클래스</strong>: 단수형 사용 (<code>Reservation</code>, <code>ReservationDate</code> 등)</li>
    <li><strong>DTO 클래스</strong>: 요청은 <code>ReservationCreateRequest</code>, 응답은 <code>ReservationGetResponse</code></li>
    <li><strong>메서드명</strong>: 동작이 명확하게 드러나도록 <strong>명사 + 동사</strong> 형태 사용 (<code>getReservationById</code>, <code>createReservation</code> 등)</li>
  </ul>
  
  <h3>1.3 Custom Exception</h3>
  <table>
    <thead>
      <tr>
        <th>서비스명</th>
        <th>에러 코드 시작 번호</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Gateway</td>
        <td>1000</td>
      </tr>
      <tr>
        <td>Auth</td>
        <td>2000</td>
      </tr>
      <tr>
        <td>User</td>
        <td>3000</td>
      </tr>
      <tr>
        <td>Coupon</td>
        <td>4000</td>
      </tr>
      <tr>
        <td>Lodge</td>
        <td>5000</td>
      </tr>
      <tr>
        <td>Review</td>
        <td>6000</td>
      </tr>
      <tr>
        <td>Reservation</td>
        <td>7000</td>
      </tr>
      <tr>
        <td>Payment</td>
        <td>8000</td>
      </tr>
      <tr>
        <td>Point</td>
        <td>9000</td>
      </tr>
    </tbody>
  </table>
  
  <hr>
  
  <h2>2. Git 컨벤션</h2>
  
  <h3>2.1 Commit Type</h3>
  <table>
    <thead>
      <tr>
        <th>Tag Name</th>
        <th>Description</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>Feat</td>
        <td>새로운 기능 추가</td>
      </tr>
      <tr>
        <td>Fix</td>
        <td>버그 수정</td>
      </tr>
      <tr>
        <td>!BREAKING</td>
        <td>API 또는 주요 변경</td>
      </tr>
      <tr>
        <td>!HOTFIX</td>
        <td>긴급 수정</td>
      </tr>
      <tr>
        <td>Style</td>
        <td>코드 포맷, 공백, 주석 등 수정</td>
      </tr>
      <tr>
        <td>Refactor</td>
        <td>리팩토링</td>
      </tr>
      <tr>
        <td>Test</td>
        <td>테스트 코드 작성</td>
      </tr>
      <tr>
        <td>Chore</td>
        <td>빌드 및 설정 수정</td>
      </tr>
      <tr>
        <td>Rename</td>
        <td>파일, 폴더명 변경</td>
      </tr>
      <tr>
        <td>Remove</td>
        <td>파일 삭제</td>
      </tr>
      <tr>
        <td>Initialize</td>
        <td>초기 설계</td>
      </tr>
    </tbody>
  </table>
  
  <h3>2.2 Commit 메시지 작성법</h3>
  <pre>
[Tag] [Domain]: Commit Message #IssueNumber
  </pre>
  <p><strong>예시:</strong></p>
  <pre>
[Feat] Reservation: 예약 생성 기능 추가 #123
[Fix] Reservation: 예약 취소 시 예외 처리 오류 수정 #124
[Initialize] Reservation: 기본 DTO 및 컨트롤러 생성 #125
  </pre>
  
<h3>2.3 이슈 전략</h3>
<ul>
  <li>모든 작업은 <b>하나의 API 단위</b>로 이슈 생성.</li>
  <li>이슈 제목 형식: <code>[Tag] 도메인 작업 내용</code></li>
  <li><strong>예시:</strong> <code>[Feature] 예약 생성 API 구현</code></li>
  </li>
</ul>

<h3>2.4 브랜치 전략</h3>
<ul>
  <li>브랜치 이름 형식: <code>feature/[도메인]/[API명]/#이슈번호</code></li>
  <li><strong>예시:</strong>
    <ul>
      <li><code>feature/reservation/create/#123</code></li>
      <li><code>fix/reservation/cancel/#124</code></li>
    </ul>
  </li>
  <li>작업 시작 전 관련 이슈를 참고하여 브랜치 생성.</li>
  <li>하나의 브랜치에서는 하나의 API 단위 작업만 진행.</li>
</ul>

<h3>2.5 Pull Request (PR) 전략</h3>
<ul>
  <li>PR 단위: 하나의 API 작업.</li>
  <li>리뷰어 최소 2명 승인 후 병합.</li>
  <li>PR 제목 형식: <code>[Tag] [도메인]: 작업 내용</code></li>
  <li><strong>예시:</strong> <code>[Feat] Reservation: 예약 생성 기능 추가</code></li>
  
  <hr>
</body>
</html>
