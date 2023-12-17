# 성능 최적화 - vite manualChunks & React.lazy

### SPA의 초기 로딩 문제점

React는 SPA기반입니다. <br/>
때문에 최상위 루트 index.html 파일에 위치하는 스크립트에 모든 모듈이 담겨 있습니다.<br/>
이로써 페이지 초기 진입 시, 당장 사용하지 않는 모듈까지 로드하기 때문에 초기 로딩 속도가 느린 문제가 있습니다.<br/>
초기 로딩 속도 개선을 위해 위해 두 가지를 생각했습니다.<br/>
1. **vite의 splitVendorChunkPlugin & manualChunks 활용** <br/>
여러 chunks로 분할하여, 비동기 청크 로드 가능
2. **React의 lazy 활용하여 dynamic import 적용** <br/>
초기 진입 시, 불필요한 모듈은 불러오지 않게 하며 앱의 초기화 로딩에 필요한 비용을 줄여줍니다.

### 1. vite의 splitVendorChunkPlugin & manualChunks 활용
<img width="677" alt="스크린샷 2023-12-17 오후 11 09 34" src="https://github.com/jeongdopark/H-Logger/assets/72500346/b2739db4-b9da-4eaa-81f5-53352d2b387f">
index size : 939.31kb <br/>
build 완료 시, size 500kb 보다 클 경우 고려해 볼 점에 대한 안내 메세지를 확인할 수 있습니다. <br/>

- using dynamic import 
- use build.rollupOptions.output.manualChunks to imporve chunking
<br/>
[Vite 공식문서](https://vitejs.dev/guide/build.html#chunking-strategy)를 참고하여 chunk를 분리하여 비대한 index size를 분산하는 방법을 확인할 수 있습니다. <br/>
vite config에 splitVendorChunkPlugin()를 적용하여 index와 vendor로 청크를 분할할 수 있습니다.
<img width="677" alt="스크린샷 2023-12-17 오후 11 12 45" src="https://github.com/jeongdopark/H-Logger/assets/72500346/346b2a86-450a-426f-a88b-81f3ac33275b">
<br/>
index size : 48.16kb <br/>
vendor size : 891.29kb
<br/>

결과를 확인해 보니, index와 vendor로 나뉜 것을 확인할 수 있습니다. <br/>
이번에는 vendor의 사이즈를 해결하기 위해서,<br/>
앞서 Vite 안내 메세지에서 언급한 rollupOptions.output.manualChunks를 사용하여 분산시킵니다.<br/>

```js
export default defineConfig({
  plugins: [react(), splitVendorChunkPlugin()],
  build: {
    rollupOptions: {
      output: {
        manualChunks(id: string) {
          if (id.includes("firebase")) {
            return "@firebase";
          }
          if (id.includes("date-fns")) {
            return "@date-fns";
          }
          if (id.includes("react-router-dom") || id.includes("react-router")) {
            return "@react-router";
          }
          if (id.includes("react-datepicker")) {
            return "@react-datepicker";
          }
          if (id.includes("tanstack")) {
            return "@react-query";
          }
        },
      },
    },
  },
});
```

<img width="525" alt="스크린샷 2023-12-17 오후 11 14 42" src="https://github.com/jeongdopark/H-Logger/assets/72500346/869a6e6b-844c-47d8-bd6e-55545689b51f">

초기 index에서 모든 모듈을 관리했는데, veondor와 chunks로 분산했습니다.


### 2.React의 lazy 활용하여 dynamic import 적용
- React.lazy는 동적 import를 호출하는 함수를 인자로 가집니다.
- lazy 컴포넌트는 Suspense 하위에서 렌더링 되어야 합니다.

[공식문서](https://ko.legacy.reactjs.org/docs/code-splitting.html)에서 안내하는 방법에 따라 적용했습니다.
- React.lazy는 동적 import를 호출하는 함수를 인자로 가지고, import에는 컴포넌트의 경로를 넘겨줍니다.
- lazy 컴포넌트는 Suspense 하위에서 렌더링 되어야 하며,Suspense는 lazy 컴포넌트가 로드되길 기다리는 동안 로딩 화면과 같은 예비 컨텐츠를 보여줄 수 있게 해 줍니다.

```js
import { Suspense, lazy } from "react";
const Calendar = lazy(() => import("../pages/calendar/Calendar.tsx"));
const Record = lazy(() => import("../pages/record/Record.tsx"));

export const RouterInfo = [
  {
    path: "/",
    element: <Layout />,
    children: [
			// - - - - - -
      {
        path: PATH_NAME.CALENDAR,
        element: (
          <Suspense fallback={<Loading />}>
            <Calendar />
          </Suspense>
        ),
        label: "calendar",
      },
      {
        path: PATH_NAME.RECORD,
        element: (
          <Suspense fallback={<Loading />}>
            <Record />
          </Suspense>
        ),
        label: "record",
      },
			// - - - - - -
    ],
  },
];
```

<img width="701" alt="스크린샷 2023-12-17 오후 11 16 04" src="https://github.com/jeongdopark/H-Logger/assets/72500346/cb896d47-7af2-480c-8bf1-f77f1ee89181">

LCP를 기준으로 6.2s → 5.5s → 3.6s의 변화를 확인할 수 있습니다.