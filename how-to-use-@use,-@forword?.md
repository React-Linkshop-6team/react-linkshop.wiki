## 지금 방식 (@import)

<img width="221" alt="스크린샷 2025-04-16 오후 2 45 25" src="https://github.com/user-attachments/assets/bfff49fe-7377-4818-8b8d-199441dc51ff" />

이렇게 쓰면 각 파일 안에 있는 변수/스타일/믹스인 전부 전역(Global)으로 퍼져서 어디서든 그냥 쓸 수 있습니다.

예: $main-color라는 변수가 있다면, 어떤 SCSS에서도 바로 씀.

❗문제점 
1. 같은 변수가 여러 파일에 있으면 충돌 날 수 있음
2. 중복 호출하면 여러 번 로딩됨
3. Sass가 더 이상 @import 지원 안 할 예정 (미래에 문제 생김)

## ✅ 새로운 방식 (@use)
<img width="203" alt="스크린샷 2025-04-16 오후 2 47 01" src="https://github.com/user-attachments/assets/da42afd6-2b66-44e3-a6e0-0dd0a946ae2f" />

이렇게 하면 이 파일 안의 변수나 믹스인을 쓸 수 있는데, 네임스페이스가 자동으로 붙습니다. (파일명.변수명처럼)

### 네임스페이스란?

<img width="249" alt="스크린샷 2025-04-16 오후 3 04 05" src="https://github.com/user-attachments/assets/3511bc9d-48c1-487d-9515-ccd6ae8063ac" />

여기서 Setting. ← 이게 네임스페이스입니다.

💥 왜 필요한가?
### 1. 이름 충돌 방지 (Name Collision Prevention)
예를 들어…

ShopCard.scss에도 $main-color

Setting.scss에도 $main-color

둘 다 @use 하게 되면…

as * 사용시: <img width="284" alt="스크린샷 2025-04-16 오후 3 04 51" src="https://github.com/user-attachments/assets/abed7216-a50d-4a1e-bbca-c14075a0177c" />
에러가 나거나, 엉뚱한 값이 들어갈 수 있습니다.

네임스페이스 사용시:

<img width="384" alt="스크린샷 2025-04-16 오후 3 05 24" src="https://github.com/user-attachments/assets/ca369950-18ea-41eb-9637-0442cb84ae0b" />

때문에 🎯 파일구조를 명확히 보여줍니다.

<img width="338" alt="스크린샷 2025-04-16 오후 3 05 54" src="https://github.com/user-attachments/assets/683c7bd9-31a8-4c53-a080-506cf37f16ba" />
→ 이 변수는 Typography.scss에서 왔다는 걸 한눈에 알 수 있습니다.

### 2. 유지보수/리팩토링이 쉬워짐
변수 이름 같은 거 다르게 바꿔도,
파일.변수 구조 덕분에 어디서 온 변수인지 명확해서 바꾸기 쉬움.

### 3. 팀 작업 시 충돌 예방
많은 사람이 작업할 땐 변수 이름이 겹치는 경우가 많아.

→ as *로 전역처럼 쓰면 위험
→ 네임스페이스 쓰면 각자 파일 안에서만 안전하게 사용 가능

<img width="255" alt="스크린샷 2025-04-16 오후 2 47 42" src="https://github.com/user-attachments/assets/868736dc-83d7-445a-a34d-0a3502a5d864" />

그런데, 이게 귀찮은 경우엔

<img width="251" alt="스크린샷 2025-04-16 오후 2 59 28" src="https://github.com/user-attachments/assets/d3b116e5-e6ca-494d-88b1-8a9afd946a4b" />

as *를 사용해 @import처럼 네임스페이스 없이 바로 사용할 수 있습니다.

💬 왜 as *를 사용하나?

1. 원래 @import 쓰던 사람한테 훨씬 익숙합니다.

2. 변수 앞에 파일명. 붙이는 거 귀찮을 때 좋습니다.

3. 빠르게 전환할 때 유용합니다. (점진적 마이그레이션 가능)

🚫 주의할 점
여러 파일에서 같은 변수명 있으면 충돌 가능성이 있기 때문에, 팀 단위 개발에서는 되도록 네임스페이스 유지 (as * 지양)

