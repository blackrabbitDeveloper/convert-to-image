<div align="center">

# Image Converter

PNG, JPEG, WebP 이미지를 브라우저에서 빠르게 변환합니다.

[![Open App](https://img.shields.io/badge/Open_App-E8795A?style=for-the-badge&logo=googlechrome&logoColor=white)](https://blackrabbitdeveloper.github.io/convert-to-image/)
[![Tests](https://img.shields.io/badge/Tests-8_passing-248A5A?style=for-the-badge)](#테스트)

</div>

> 파일을 서버에 업로드하지 않는 BlackRabbit Utils의 local-first 이미지 도구입니다.

## 주요 기능

- PNG, JPEG, WebP 형식 변환
- JPEG 및 WebP 출력 품질 조절
- 여러 이미지 일괄 처리 및 ZIP 다운로드
- Dark/Light 공통 테마와 반응형 인터페이스

## 사용법

1. [Image Converter](https://blackrabbitdeveloper.github.io/convert-to-image/)를 엽니다.
2. 이미지를 끌어 놓거나 클릭해 선택합니다.
3. 출력 형식과 품질을 지정한 뒤 **변환**을 누릅니다.
4. 단일 파일 또는 ZIP 묶음으로 저장합니다.

## 로컬 실행

```bash
npm install
npm run dev
```

브라우저에서 <http://localhost:8000>을 엽니다.

## 테스트

```bash
npm test
```

## 기술

- Vanilla HTML, CSS, JavaScript
- Canvas API
- JSZip
- GitHub Pages

## 개인정보

이미지 변환은 브라우저 안에서 이루어지며 파일을 별도 서버로 전송하지 않습니다.

## 라이선스

[MIT](LICENSE)
