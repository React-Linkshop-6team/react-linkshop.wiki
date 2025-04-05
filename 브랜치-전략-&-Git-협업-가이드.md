# 📌 브랜치 전략 & 협업 가이드

## 목차
1. 브랜치 구조  
2. 브랜치 네이밍 규칙  
3. 작업 및 PR 흐름  
4. 리뷰 및 머지 규칙  
5. 배포 전략  
6. 기타 협업 규칙  

---

## 1. 브랜치 구조

```
main ← 배포 브랜치
  └── dev ← 팀 전체 기능 통합 브랜치
       └── feat/{기능명} ← 각자 기능 개발 브랜치
```

---

## 2. 브랜치 네이밍 규칙

- `feat/{기능명}` 형식으로 작성  
- 예시:
  - `feat/login-form`
  - `feat/product-list`
  - `feat/cart-ui`

---

## 3. 작업 및 PR 흐름

1. `dev` 브랜치 기준으로 새로운 브랜치 생성
   ```bash
   git checkout dev  # dev 브랜치로 이동
   git pull origin dev  # 최신 dev 반영  
   git checkout -b feat/기능명  # 개인 기능 개발 브랜치 생성
   ```

> 이때 pull 안 받고 바로 push 하면? conflict 에러날 수 있음., 그 이유는 다른 팀원이 feat 브랜치에서 기능 개발 후, pr 받고 dev에 merge 했는데, 내가 Pull 안 받고 작업을 하면 이미 merge된 dev와 내가 가져온 브랜치의 싱크가 맞지 않기 때문.

<br>

2. 작업 후 커밋 → 원격 저장소로 Push
   ```bash
   git push origin feat/login-form
   ```

3. GitHub에서 dev 브랜치로 Pull Request 생성

--- 

## 4. 리뷰 및 머지 규칙
	•	팀원 중 2명 이상 approve 시 머지 가능
	•	리뷰는 가볍게라도 꼭 해보기 (코드 리뷰 연습 겸)
	•	PR 승인이 나면 작성자가 직접 dev 브랜치로 merge

⚠️ main 브랜치에는 직접 머지 ❌ 금지

---

## 5. 배포 전략
	•	배포가 필요한 시점에 dev → main 으로 merge

---

## 6. 기타 협업 규칙
	•	커밋 메시지는 자유지만, 한눈에 이해할 수 있도록 명확하게 작성
	•	브랜치명, PR 제목도 기능이 잘 드러나도록 명확하게 작성
---