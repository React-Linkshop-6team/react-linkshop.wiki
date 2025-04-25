# WebP

구글이 만든 이미지 포맷 → 차세대 이미지 형식

### 기대 효과

**⇒ 용량 감소, 속도 향상**

png 는 픽셀 하나하나 정보를 그대로 저장 한다면,
webP는 **이미지 내 중복되는 패턴, 색상 블록, 움직임** 등을 분석해서 최대한 반복을 줄이는 방식

(편집 기능이 필요한게 아니라면 웹에서는 WebP가 거의 모든 부분에서 장점 가짐)

### 사용

Chrome, Edge, Safari, Firefox, Android WebView 등의 브라우저에 지원 되어,
YouTube, Google Play, eBay, WhatsApp 등 대형 서비스 
대부분의 웹사이트가 **WebP를 사용 중** 

### webP 변환 방법

1. 프론트에서 변환 후, swagger에 전달 ✅
2. 백엔드 에서 변환

```jsx
// hooks/useWebpConverter.js
import { useCallback } from 'react'

export const useWebpConverter = () => {
  const convertToWebP = useCallback(file => {          //Promise를 리턴
    return new Promise((resolve, reject) => {          //성공or실패 시 전달 함수 
      const img = new Image()
      const reader = new FileReader()      //선택된 파일을 읽어오는 도구 

      reader.onload = e => (img.src = e.target.result)  //이미지가 브라우저메모리에 로드 
      reader.onerror = reject    //에러나면 reject 로 에러처리 
      reader.readAsDataURL(file) //파일을 Base64 문자열로 변환

      img.onload = () => {
        const canvas = document.createElement('canvas')
        canvas.width = img.width                     //이미지 크기만큼 캔버스 생성
        canvas.height = img.height
        const ctx = canvas.getContext('2d')          // 이미지 그려넣음 (2차원)
        ctx.drawImage(img, 0, 0)                  //그릴 이미지, 그림 그려넣기시작할 좌
        canvas.toBlob(                         // // blob은 캔버스를 웹피 형식으로 변환
          blob => {
            if (blob) {                         //변환 성공 시 
              const webpFile = new File([blob], file.name.replace(/\.\w+$/, '.webp'), {
                // 서버 업로드를 위해 blob을 실제 File객체로 변환 / 확장자webp로 변환 
                type: 'image/webp',          //'image/webp': 뽑을 파일의 형식
              })
              resolve(webpFile)
            } else {
              reject(new Error('WebP 변환 실패'))
            }
          },
          'image/webp',
          0.8                                     //압축률 / 1에 가까울수록 고화질 
        )
      }
    })
  }, [])

  return convertToWebP
}

```

```jsx
try {
    const webpFile = await convertToWebP(file) // ← 여기서 변환
    const uploadedUrl = await uploadImage(webpFile)
    }
```

### 흐름:

1. `convertToWebP(file)`을 호출하면,
2. `FileReader`가 이미지 파일을 Base64로 읽고,
3. `img.src`에 할당 → 이미지 로드됨.
4. 이미지가 `onload` 되면 → `canvas`에 그림.
5. `canvas.toBlob()`으로 WebP 포맷으로 변환.
6. 변환된 Blob을 새 `File`로 감싸서 반환

### **Base64 문자열**

→ 이미지를 텍스트처럼 표현하는 방식 
      이걸 `<img src="...">`에 넣으면 외부 요청 없이 브라우저에서 바로 그림

### 변환

 1. `canvas.toBlob(...)` → **이미지 포맷 변환**

역할: "이미지를 WebP 형식의 데이터로 바꿔주는 과정"

**화면에 그린 이미지(canvas 위)** 를 WebP 포맷으로 압축하고 변환해서 **`Blob`(데이터 덩어리)** 로 만들어줌 

`canvas.toBlob(..., 'image/webp', 0.8)`

이때 생긴 `blob`은 아직 파일처럼 보이지 않음, 그냥 이미지 데이터 덩어리

1. `new File([blob], '이름', { type: 'image/webp' })` → **Blob → File 변환**
역할: "Blob을 실제 `File` 객체로 포장"
    
    서버로 보낼 때는 `File` 타입이어야 하기 때문에, 만든 `blob`을 진짜 '파일처럼' 포장해주는 과정
    

---

### 굳이 캔버스에 그림?

브라우저는 파일 포맷 변환을 직접 지원하지 않으므로, 직접 그리고 내보내는 방법을 사용해야 함 

### 다른 이미지 포맷들

간단한 이미지 → PNG, JPG

✅ **화질 + 용량 중요 → WebP, AVIF**

아이폰 이미지 → HEIC

아이콘, 로고, 그래픽 → SVG

움짤 → WebP (or GIF)

### WebP , AVIF 비교

- 손실 압축 및 무손실 압축 모두 지원
- WebP보다 더 높은 압축률과 품질 제공
- WebP보다 파일 크기가 더 작아 효율적임
- 고풀질 이미지 및 색상 지원으로 선명함 유지
- 인코딩 속도가 느릴 수 있음
- 최신 브라우저에서 지원(크롬 85 이상, 파이어폭스 93 이상 등) -> 최신 브라우저에서 점차 지원 확대 중
- 일부 브라우저와 플랫폼에서는 지원하지 않음

**⇒ 지원 브라우저가 적어서 fallback을 함께 사용**