## 폴더 네이밍
- 컴포넌트를 담는 폴더의 첫 글자는 대문자
- 그 외 소문자
```css
api
 ┣ mockdatas
 ┃ ┣ background-images.json
 ┃ ┗ profile-images.json
 ┗ index.js

components
 ┣ Button
 ┃ ┣ Button.jsx
 ┃ ┣ Button.module.scss
 ┃ ┣ ButtonToggle.jsx
 ┃ ┣ ButtonToggle.module.scss
 ┃ ┗ index.js
 ┗ Header
   ┣ Header.jsx
   ┗ index.js
```

## index.js 사용
- index.js를 사용해 export 활용
```css
Button
 ┣ Button.jsx
 ┣ Button.module.scss
 ┣ ButtonToggle.jsx
 ┣ ButtonToggle.module.scss
 ┗ index.js
```

`index.js`
```js
export { default as Button } from './Button';
export { default as ButtonToggle } from './ButtonToggle';
```
## 데일리 스크럼
### 🎳김가은

***1. 어제까지 무엇을 완료했는가?***
- input, dropdown, texteditor 개발 시작

***2. 오늘 무엇을 계획하고 있는가?***
-  input, dropdown, texteditor 개발 완료


***3. 어떤 문제점이 있거나 도움이 필요한 것이 있는가?***
- 파일 네이밍, 폴더구조 컨벤션 정리가 필요합니다!

### 🦖김보경

***1. 어제까지 무엇을 완료했는가?***
- useFetch 함수 제작 및 card_list component 작업 시작

***2. 오늘 무엇을 계획하고 있는가?***
- card list 이하 CardOverview component 완성

***3. 어떤 문제점이 있거나 도움이 필요한 것이 있는가?***
- 서버에서 fetch할 주소에 아직 데이터가 없는듯 함 = **해결**: 임시적으로 다른 주소로 변경


### 🕧김진아

***1. 어제까지 무엇을 완료했는가?***
- 카드 컴포넌트 부분 화면 구현

***2. 오늘 무엇을 계획하고 있는가?***
- 카드에 데이터 작업

***3. 어떤 문제점이 있거나 도움이 필요한 것이 있는가?***
- 데이터 불러오는게 아직까지는 익숙하지 않아서 주강사님과 같이 스터디

### 👔임채민

***1. 어제까지 무엇을 완료했는가?***
- Header 컴포넌트 中 카카오톡 공유 기능(완성), 이모지 토글 구현 중

***2. 오늘 무엇을 계획하고 있는가?***
- 이모지 토글 완성 목표

***3. 어떤 문제점이 있거나 도움이 필요한 것이 있는가?***
- 이모지 데이터 어디서, 어떻게 fetch 하는지?
- 00명이 작성했어요, 데이터 어디서, 어떻게 가져오는지?

### 🩴정봉찬

***1. 어제까지 무엇을 완료했는가?***
- Toggle Button을 제외한 공용 버튼 컴포넌트 생성

***2. 오늘 무엇을 계획하고 있는가?***
- Toggle Button 컴포넌트

***3. 어떤 문제점이 있거나 도움이 필요한 것이 있는가?***
- 작업한 공용 버튼 컴포넌트가 피그마 시안의 요구사항을 충족하지 못해서 수정이 많이 필요합니다.