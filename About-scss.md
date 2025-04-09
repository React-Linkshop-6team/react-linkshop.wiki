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

### 1. 변수 사용 ($)
SCSS에서는 $ 기호로 변수를 선언하고 재사용할 수 있습니다.

<img width="296" alt="스크린샷 2025-04-09 오후 12 29 37" src="https://github.com/user-attachments/assets/aa2b9de6-1252-4d0f-8b7d-247c3e78bee1" />

변수를 사용하면, 변경 용이성: 변수 하나만 바꾸면 전체 스타일이 바뀌고 코드 가독성 증가합니다.

### 2. 믹스인 (Mixin)
mixin은 재사용 가능한 스타일 블록이에요. 함수를 스타일에 적용하는 것처럼 사용할 수 있습니다.

<img width="249" alt="스크린샷 2025-04-09 오후 12 30 47" src="https://github.com/user-attachments/assets/31cf5fca-d80e-4b50-8eaf-53c4096a530a" />

믹스인을 사용하면, 반복되는 스타일을 묶어서 재사용 가능하고 가변 인자도 받을 수 있어서 범용성이 높습니다.

### 3. @extend
다른 클래스의 스타일을 상속(extend) 받을 수 있게 해줍니다.

<img width="264" alt="스크린샷 2025-04-09 오후 12 31 35" src="https://github.com/user-attachments/assets/2eb249bd-f57a-4ec9-ab06-51f4bbcf8eb2" />

이렇게 하면 .primary-button은 .base-button의 스타일을 복사하지 않고 상속받습니다. (컴파일된 CSS에서는 한 줄로 묶입니다.)
중복 없이 스타일 공유 가능,클래스 간 관계 명확해집니다.

⚠️ 주의: 여러 클래스가 한 선택자로 묶이기 때문에, 의도치 않게 스타일이 공유될 수 있음 / 유지보수에는 mixin이 더 적합한 경우도 많음

### 4. 반복문/조건문 SCSS는 프로그래밍처럼 반복과 조건 처리가 가능해요.

<img width="247" alt="스크린샷 2025-04-09 오후 12 32 58" src="https://github.com/user-attachments/assets/33582cfb-0846-4217-a73e-37e9697a3d80" />

결과

<img width="256" alt="스크린샷 2025-04-09 오후 12 33 12" src="https://github.com/user-attachments/assets/3067e7cf-8b77-4f23-8341-3e5de5eb8549" />

반복문/조건문의 활용 예시: 다양한 버튼 스타일 자동 생성 반복되는 유틸리티 클래스 생성 (spacing, font-size 등) 다크모드/라이트모드 테마 처리를 할 때 사용할 수 있습니다.

최신 CSS도 중첩은 가능하지만, SCSS의 변수, 재사용성, 반복/조건문, 파일 분할까지는 지원 안 하기 때문에
scss를 사용하는것이 좀 더 안전합니다!
