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
- 작업

***2. 오늘 무엇을 계획하고 있는가?***
- 작업

***3. 어떤 문제점이 있거나 도움이 필요한 것이 있는가?***
- 작업

### 🦖김보경

***1. 어제까지 무엇을 완료했는가?***
- 작업

***2. 오늘 무엇을 계획하고 있는가?***
- 작업

***3. 어떤 문제점이 있거나 도움이 필요한 것이 있는가?***
- 작업


### 🕧김진아

***1. 어제까지 무엇을 완료했는가?***
- 작업

***2. 오늘 무엇을 계획하고 있는가?***
- 작업

***3. 어떤 문제점이 있거나 도움이 필요한 것이 있는가?***
- 작업

### 👔임채민

***1. 어제까지 무엇을 완료했는가?***
- 작업

***2. 오늘 무엇을 계획하고 있는가?***
- 작업

***3. 어떤 문제점이 있거나 도움이 필요한 것이 있는가?***
- 작업

### 🩴정봉찬

***1. 어제까지 무엇을 완료했는가?***
- 작업

***2. 오늘 무엇을 계획하고 있는가?***
- 작업

***3. 어떤 문제점이 있거나 도움이 필요한 것이 있는가?***
- 작업