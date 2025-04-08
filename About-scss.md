# css, scss 차이점

## CSS(Cascading Style Sheets)란?
웹 페이지의 스타일(색, 크기, 간격 등)을 정의하는 언어
HTML 구조에 시각적인 표현을 더함

<img width="234" alt="스크린샷 2025-04-08 오후 8 26 45" src="https://github.com/user-attachments/assets/550962a5-08a6-4a9f-bff5-3c1bf0a57df0" />

## SCSS란?(Sassy CSS (CSS의 확장 버전))
CSS를 더 효율적이고 체계적으로 작성할 수 있게 만들어진 문법
CSS 문법 그대로 사용 가능 + 변수, 중첩,재사용, 조건문 등 다양한 기능 제공

<img width="358" alt="스크린샷 2025-04-08 오후 8 27 28" src="https://github.com/user-attachments/assets/d1dfb51a-64db-4943-9f21-74eee59bf813" />

## CSS와 SCSS의 주요 차이점
### 요즘 CSS에서도 중첩(nesting)이 어느 정도 지원되기 시작했습니다. 
<img width="222" alt="스크린샷 2025-04-08 오후 8 30 18" src="https://github.com/user-attachments/assets/6b538dd0-320d-4002-84ce-5fc8aa7fd190" />

📌 예전에는 SCSS에서만 가능하던 문법이죠!

그래서 SCSS처럼 쓸 수는 있지만, 여전히 완전히 같지는 않아요. 아래에서 차이를 정리해두겠습니다. 👇

항목 | 최신 CSS | SCSS
-- | -- | --
중첩 지원 | O (일부 가능) | O (완전 지원)
변수 | --main-color 같은 CSS 변수만 가능 | $main-color, 함수와 조건 사용 가능
반복문/조건문 | ❌ 없음 | ✅ 가능
믹스인(mixin), extend | ❌ 없음 | ✅ 있음
파일 나누기 | 제한적 (부분 모듈화 어려움) | ✅ @import, @use 가능
컴파일 필요 | ❌ 없음 (브라우저에서 직접 해석) | ✅ 필요 (SCSS → CSS로 변환)


최신 CSS도 중첩은 가능하지만, SCSS의 변수, 재사용성, 반복/조건문, 파일 분할까지는 지원 안 하기 때문에
scss를 사용하는것이 좀 더 안전합니다!
