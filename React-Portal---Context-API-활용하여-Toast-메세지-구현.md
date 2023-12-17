# React Portal과 Context API 활용하여 Toast 메세지 구현
<p align="center">
<img src="https://github.com/jeongdopark/H-Logger/assets/72500346/9a525c0d-73b8-410a-891b-4d1164b063ce" width="700px"/>
</p>

- ### React Portal 사용한 이유 <br/>
React Portal을 사용하면 컴포넌트가 DOM의 다른 위치에서 렌더링할 수 있습니다. <br/>
어떤 곳에서 사용되든 외부의 지정된 위치에서 렌더링을 할 수 있습니다. <br/>
부모 컴포넌트 스타일링 속성의 제약으로부터 자유로운 이점이 있습니다. <br/>
Toast 컴포넌트는 부모 컴포넌트의 스타일링과는 독립적인 특징이 있어서 Portal을 사용하기에 적합했습니다.<br/>

- ### Context API 사용한 이유
여러 컴포넌트에서 Toast 메세지가 사용됩니다. <br/>
Toast 메세지의 상태를 전역으로 관리하여 프로젝트 모든 곳에서 호출되는 Toast 메세지를 순서에 맞게 관리할 수 있습니다. <br/>

--- 
### 구현 과정
### 1. Portal을 통해 Toast 메세지 렌더링 될 위치 최상단에 설정
```js
<html lang="en">
  <body>
    <div id="root"></div>
    <div id="toast"></div>
  </body>
</html>
```
### 2. Toast Provider 설정
- toasts : Toast 보관할 배열
- addToast : 새로운 Toast 생성 [ 고유한 key를 생성하기 위해 Math.random으로 key생성 ]
- removeToast : Toast 삭제 [ First In First Out, 가장 먼저 실행된 Toast 메세지를 삭제하기 위해 shift 사용 ]

```js
export const ToastContext = createContext<IToastContext | null>(null);

export const ToastProvider = ({ children }: { children: React.ReactNode }) => {
  const toast = document.getElementById("toast")!;
  const [toasts, setToasts] = useState<IToast[]>([]);

  const actions = useMemo(
    () => ({
      addToast(type: ToastType, text: string) {
        const uid = Math.floor(Math.random() * 99999);
        setToasts((currentToasts) => [...currentToasts, { type, text, uid }]);
      },
      removeToast() {
        setToasts((currentToasts) => {
          const updatedToasts = [...currentToasts];
          updatedToasts.shift();
          return updatedToasts;
        });
      },
    }),
    []
  );

  const value = useMemo(() => ({ toasts, actions }), [toasts, actions]);

  return (
    <ToastContext.Provider value={value}>
      {children}
      {createPortal(
        <React.Fragment>
          {toasts.map((e: IToast) => (
            <Toast type={e.type} text={e.text} key={e.uid} />
          ))}
        </React.Fragment>,
        toast
      )}
    </ToastContext.Provider>
  );
};

```

### 3. Toast 컴포넌트
- setTimeout : Toast 메세지는 일정 시간이 지나면 사라집니다. useEffect로 Toast 컴포넌트가 마운트됐을 때 removeToast를 실행하는 setTimeout을 실행합니다. <br/>


```js
const Toast = ({ text, type }: IToast) => {
  const toastTime = useRef<any>(null);
  const toast = useContext(ToastContext);

  useEffect(() => {
    toastTime.current = setTimeout(() => {
      toast?.actions.removeToast();
    }, TOAST_DURATION.DURATION.SET_TIMEOUT);

    return () => {
      clearTimeout(toastTime.current);
    };
  }, []);
  return (
    <S.Toast type={type}>
      {text}
      <S.ProgressBar duration={TOAST_DURATION.DURATION.ANIMATION} type={type}></S.ProgressBar>
    </S.Toast>
  );
};

export default Toast;

```

