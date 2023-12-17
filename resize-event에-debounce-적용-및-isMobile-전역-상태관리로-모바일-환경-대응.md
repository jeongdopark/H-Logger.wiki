## resize event에 debounce 적용 및 isMobile 전역 상태관리로 모바일 환경 대응

반응형을 제공하기 위해서는 CSS Media Query을 사용했습니다. <br/>
하지만 CSS Media Query만으로 반응형을 구현했을 때 문제를 마주했습니다. 
<br/><br/>

## **🚨문제 : Viewport 크기에 따라 다른 컴포넌트**

|<img width="400" height="300" src="https://github.com/jeongdopark/H-Logger/assets/72500346/11b6b4d1-98af-4635-b6be-6be52a9a1ad5"/>>|<img height="300" src="https://github.com/jeongdopark/H-Logger/assets/72500346/26af81dc-1ca0-4218-8273-bdd0dc8bf246"/>|
|------------------|----------------------|
|웹                 |        모바일         |

<br/>




**Viewport 크기에 따라 다른 컴포넌트가 필요**했고, 즉 React 조건부 렌더링 처리가 필요했습니다. <br/>
Window객체 내 Viewport 정보를 활용하여 현재 화면의 크기 상태를 추적하기 위해 `isMobile` 상태 값을 추가했습니다.

## resize event와 전역 상태관리
연속적인 resize event를 방지하기 위해 debounce를 적용하였고, <br/>
여러 컴포넌트에서 사용될 isMobile 상태 값을 전역으로 관리하였습니다. <br/>

```js
export const ViewportContext = createContext({
  isMobile: false,
});

export const ViewportProvider = ({ children }: { children: React.ReactNode }) => {
  const IS_MOBILE = !matchMedia("screen and (min-width: 850px)").matches;
  const [isMobile, setIsMobile] = useState(IS_MOBILE);

  const handleResize = () => {
    setIsMobile(window.innerWidth < 750);
  };

  useEffect(() => {
    window.addEventListener("resize", debounce(handleResize, 100));

    return () => {
      window.removeEventListener("resize", handleResize);
    };
  }, []);

  const theme = { isMobile }; // 테마 객체 정의

  return (
    <ViewportContext.Provider value={{ isMobile }}>
      <ThemeProvider theme={theme}>{children}</ThemeProvider>
    </ViewportContext.Provider>
  );
};

```

### isMobile 사용 (조건부 처리)
```js
return isMobile ? (<S.Dot></S.Dot>) : (<S.TagBox key={idx}> {e.category} {e.time}</S.TagBox>);
```

```js
<Input
    name="title"
    title="미션 제목"
    size={isMobile ? "M" : "L"}
    placeholder="미션 제목을 입력하세요."
    value={title}
    onChange={onChange}
/>
```

