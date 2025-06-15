### 🔧 React로 Chrome Extension을 개발하게 된 이유

크롬 익스텐션은 바닐라 JavaScript만으로도 빠르게 개발할 수 있지만, 현재 웹 개발 환경에서는 **React를 중심으로 UI를 구성**하는 것이 일반적입니다.  
이에 따라 사용자에게 더 구조적이고 재사용 가능한 UI 컴포넌트를 제공하기 위해, React를 기반으로 크롬 익스텐션을 빌드하는 방식을 선택하였습니다.

React 프로젝트를 크롬 익스텐션 구조에 맞게 번들링하기 위해 **Vite**를 사용하였고, 기능 목적에 따라 두 개의 빌드 설정 파일(`vite.init.config.js`, `vite.iframe.config.js`)로 구성하였습니다.

---

### 📁 폴더 구조 설명
```
.
├── README.md                 # 프로젝트 설명
├── dist                     # 빌드 결과물이 출력되는 폴더
├── eslint.config.js         # 린트 설정 파일
├── node_modules             # 의존성 모듈
├── package-lock.json
├── package.json             # 스크립트 및 의존성 정의
├── public                   # 정적 리소스 (index.html 등)
├── src                      # React 소스 코드
├── vite.iframe.config.js    # iframe에 삽입될 UI 빌드용 Vite 설정
└── vite.init.config.js      # content script 등 초기 실행용 빌드 설정
``` 


🧩 주요 특징
* lib + IIFE 형식
content script는 일반 웹 페이지에 삽입되므로, 번들 결과는 글로벌 스코프에서 바로 실행 가능한 IIFE (즉시 실행 함수) 형식이어야 합니다.
→ HTML에 <script src="..."></script>로 삽입 시 즉시 실행됩니다.
* lib 설정
lib 설정을 사용하면 Vite는 일반적인 웹앱이 아닌 라이브러리 번들링 방식으로 컴파일합니다.
React 컴포넌트를 content script처럼 “삽입해서 실행”할 때 유용합니다.  

### ⚙️ vite.init.config.js 설명

```js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { resolve } from 'path';

export default defineConfig({
  plugins: [react()],
  define: {
    'process.env.NODE_ENV': JSON.stringify('production'),
  },
  build: {
    outDir: 'dist',
    lib: {
      entry: resolve(__dirname, 'src/App.jsx'), 
      name: 'App',
      formats: ['iife'],            // IIFE 형식으로 번들링
      fileName: () => 'js/App.js',
    },
    rollupOptions: {
      output: {
        entryFileNames: 'js/[name].js',
      },
    },
  },
});
```

### vite.iframe.config.js

```js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { resolve } from 'path';

export default defineConfig({
  plugins: [react()],
  build: {
    outDir: 'dist',
    emptyOutDir: false,
    rollupOptions: {
      input: {
        Main: resolve(__dirname, 'src/toggle/Main.jsx'),
        index: resolve(__dirname, 'public/index.html'),
      },
      output: {
        entryFileNames: 'js/[name].js',
      },
    },
  },
}); 
``` 

### Vite로 빌드된 결과 (dist)
```
.
├── assets
│   └── Main-COn20UU0.css
├── icon48.png
├── index.html
├── js
│   ├── App.js
│   ├── Main.js
│   └── index.js
├── manifest.json
└── public
    └── index.html
```


이렇게 생성된 `dist` 폴더는 크롬 익스텐션의 `manifest.json`에서 script, HTML 경로로 사용되며, `zip` 압축 후 크롬에 업로드하여 배포할 수 있습니다.
