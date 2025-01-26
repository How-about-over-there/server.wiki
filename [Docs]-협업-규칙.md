# 📌 협업 규칙
- 작업 단위별 이슈를 작성합니다.
- 이슈별로 브런치 전략에 따라 브런치를 생성합니다.
- 생성한 브런치로 이동해 작업을 진행합니다.
- PR 을 작성하
- 2명 이상 Approve
- 스쿼시로 머지합니다.



## 📰 PR 규칙
**[PR과 커밋은 최대한 작은 단위로 쪼개기]**

PR과 커밋은 최소 작업단위를 기준으로 작으면 작을수록 좋습니다.
- 1개의 커밋에는 1개의 행위만 들어가도록 하기
- 1개의 PR에는 1개의 작업만 들어가도록 하기
💡 1개의 기능 기준으로 하기(하나의 API 단위)

<br></br>

## 🎄 브랜치전략
***develop***

개발 중인 브랜치

 ***feature/[domain]***

도메인 별 브랜치

`feature/도메인이름` 형식으로 작성하고, 너무 단위가 커지면 각 기능을 세부적으로 나눈다

Master → 완벽한서비스

develop → 개발 중인 코드들 병합

develop / feat/user/signup   → 작업을 하고

develop → master - > 배포

재사용 때문에 브랜치 삭제하는게 맞다는 거로 

- **Branch 이름 예시:**
    - `feature/product/create/#이슈번호`
    - `fix/product/create/#이슈번호`
    - `Initialize/coupon/#이슈번호`

💡 fix나 refactor등등 로 할때도 같음

<br></br>

## 📑 커밋 컨벤션

```
[Tag name] Domain: 설명
```

| Tag Name | Description |
|-----------|----------|
| Feat     | 새로운 기능을 추가    |
| Fix | 버그 해결 및 수정 사항     | 
| HotFix | 급하게 치명적인 버그를 고쳐야 하는 경우  | 
| Style | 코드 포맷 변경, 세미콜론 누락, 공백 제거 등   |
| Refactor | 코드 리팩토링 (구조 수정, 성능, 가독성 개선 등)   | 
| Comment | 필요한 주석 추가 및 변경   | 
| Docs | 문서 수정   | 
| Test | 테스트 코드, 리펙토링 테스트 코드 추가, Production Code(실제로 사용하는 코드) 변경 없음   | 
| Build | 빌드 업무 수정   | 
| Rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우   | 
| Remove | 파일을 삭제하는 작업만 수행한 경우   | 
| Initialize | 설계   | 

