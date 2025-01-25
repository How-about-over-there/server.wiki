### 쿠폰 발급에서 SortedSet 자료구조를 왜 사용하지 않았는지?

SortedSet 의 zadd 명령어는 O(log^n) 의 복잡도를 가지고 있습니다.

즉 추가되면 추가될 수록 느려지게 되고.

쿠폰 발급을 받은 사용자 수가 많아질 수록 느려집니다.

### 그래서 Set을 사용하였고 INCR, DECR을 같이 사용하였습니다.

SortedSet을 사용하는 것 보다 Set을 사용하는 것이 더 좋아보였다.

<aside>


💡sismemeber, sadd, scard 는 O(1) 로 아주 빠른 속도를 갖고 있기 때문입니다.

</aside>

1. 클라이언트의 요청이 있을때 sismember로 이미 발급이 되었는지 확인
2. `DECR로 -1 0보다 작아지면 INCR로 `
3. sadd 로 발급 set 에 추가

연산을 Lua Script 로 작성해 한꺼번에 Atomic 하면서도 빠른 속도를 지원가능하게 하였습니다.

<aside>


💡정합성(Consistency)**을 유지하고 데이터 무결성을 보장,
그리고 동시성 제어 성공!

</aside>