# ✨ 팀 코드 스타일 가이드 (ESLint + Prettier) (ESLint   Prettier with. 우아한형제들) 

### 우리 팀은 협업 시 코드 스타일을 통일하기 위해 아래 도구들을 설정했습니다. (참고 사이트: https://techblog.woowahan.com/15903/)
---
## 먼저 ESLint 와 Prettier란?
1. **ESLint**: JS & TS코드를 위한 정적 코드 분석 도구입니다. 정적 코드 분석이란, 코드를 실제로 실행하지 않고 코드의 문법, 스타일, 오류 등을 점검하는 것을 의미합니다. 
ESLint는 코드 품질을 유지하고 코딩 스타일의 일관성을 지키기 위한 목적으로 사용됩니다. 

2. **Prettier**: 코드 포매터(Formatter)로, 코드의 형식을 자동으로 정리해주는 도구입니다. 이 도구는 코딩 스타일 자동화, 개발자 간 충돌 감소 등의 목적으로 사용됩니다. 
---
## ⭐️ 시작전 체크. 설정 적용 시 체크 
1. github에서 clone
2. 터미널에서 npm install 진행 (이유는, node_modules가 git에 안올라가기때문에 의존성 설치를 진행)
3. 자기 로컬에 ESLint + Prettier 확장설치가 되어있는지)
4. 설정 적용 테스트 


## 📦 설치 명령어 (처음 1회만)

터미널에서 다음 명령어를 실행해 주세요:

```bash
npm install -D eslint prettier eslint-plugin-react eslint-plugin-react-hooks eslint-plugin-import eslint-plugin-jsx-a11y @eslint/js
```


```bash
npm run lint     # ESLint로 코드 검사
npx prettier --write . #prettier 정상 동작하는지
```

```bash
npm list --depth=0 // 이렇게 했는데, Prettier가 없는경우
npm install -D prettier // 설치

npx prettier --write . // 현재 디렉토리 전체 파일을 Prettier 스타일로 자동 포맷
```
---

## ✅ 사용 도구

| 도구        | 설명                                           |
|-------------|------------------------------------------------|
| ESLint      | 코드 문법 검사기 및 코드 스타일 가이드 적용 도구 |
| Prettier    | 코드 자동 포맷 도구                            |
| VSCode 설정 | 저장 시 자동으로 코드 포맷 및 린팅 적용         |


---

## 🧑‍💻 VSCode 필수 설정

1.	다음 두 가지 확장(Extension)을 설치해주세요:
	•	ESLint, Prettier

아래 설정은 프로젝트 내부의 .vscode/settings.json에 포함되어있습니다. (VS Code에서 저장할 때 자동으로 Prettier 포맷팅 + ESLint fix까지 적용되도록 해주는 설정)

```bash
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll": true,
    "source.fixAll.eslint": true
  },
  "eslint.validate": ["javascript", "javascriptreact"],
  "prettier.requireConfig": true
}
```

---

## 🎯 주요 코드 스타일 규칙

| 규칙| 내용 |
| :- | :- |
| 세미콜론 사용 여부 | ❌ 사용하지 않음 (semi: false) |
| 따옴표 스타일 | ' (sigle quote 사용, "" 로 저장해도 강제로 변환) |
| 들여쓰기 | 2칸 (tabWidth: 2) |
| 최대 줄 길이 | 100자 (printWidth: 100) |
| 마지막 쉼표(trailing comma) | ES5 기준으로 허용 |

---

## ✅ 적용 확인 방법

	1.	임의의 JS/JSX 파일에 세미콜론을 넣고 저장해보세요.
	2.	저장 시 자동으로 세미콜론이 제거된다면 설정이 잘 작동하는 것입니다.
	3.	또는 다음 명령어로 수동 검사/포맷도 가능합니다:

```bash
npm run lint    # ESLint 검사
npm run format  # Prettier로 코드 포맷
```

---

## 📌 문제 해결 팁

	•	저장 시 포맷이 안 될 경우:
	•	VSCode 다시 시작
	•	.vscode/settings.json이 제대로 설정되었는지 확인
	•	파일 확장자가 .js, .jsx, .ts, .tsx인지 확인
