> [HEROPY.DEV — Zustand 핵심 정리](https://www.heropy.dev/p/n74Tgc) 기반으로 요약 정리했습니다.

---

## 📌 목차

1. 왜 Zustand를 쓰는가?
2. 스토어 만들기
3. 상태 읽고 쓰기 — set과 get
4. Selector — 필요한 것만 구독하기
5. TypeScript와 함께 쓰기
6. 미들웨어
7. subscribe — 리렌더링 없는 구독
8. Q&A
9. 참고 자료

---

## 1. 왜 Zustand를 쓰는가?

> 📎 [Introduction](https://zustand.docs.pmnd.rs/learn/getting-started/introduction)

앱이 커지면 여러 컴포넌트가 **같은 상태를 공유**해야 하는 상황이 생긴다.

가장 먼저 떠오르는 해결책 두 가지가 있는데, 둘 다 문제가 있다.

```js
// ❌ 방법 1: 그냥 전역 변수
const state = { count: 0 };
state.count += 1;
// → 값은 바뀌지만 React가 눈치채지 못함 → 화면 갱신 안 됨
```

```jsx
// ❌ 방법 2: Context API
<CountContext.Provider value={count}>
  <A />
  <B />  {/* count가 바뀌면 A, B, C 전부 리렌더링 */}
  <C />
</CountContext.Provider>
// → 관련 없는 컴포넌트까지 전부 리렌더링됨
```

**Zustand는 이 두 문제를 동시에 해결한다.**

- Provider 없이 어디서나 바로 접근 가능
- 내가 구독한 상태가 바뀔 때만 해당 컴포넌트만 리렌더링

---

## 2. 스토어 만들기

> 📎 [create API](https://zustand.docs.pmnd.rs/reference/apis/create)

Zustand에서 상태는 **스토어(Store)** 라는 단위로 관리한다. 스토어를 만들면 그 자체가 훅이 된다.

```ts
import { create } from 'zustand';

const useCountStore = create((set) => ({
  // 상태
  count: 0,

  // 액션 (상태를 바꾸는 함수)
  increment: () => set((state) => ({ count: state.count + 1 })),
  reset: () => set({ count: 0 }),
}));
```

컴포넌트에서는 이렇게 쓴다.

```tsx
function Counter() {
  const count = useCountStore((state) => state.count);
  const increment = useCountStore((state) => state.increment);

  return <button onClick={increment}>{count}</button>;
}
// Provider 없이 그냥 가져다 쓰면 됨
```

---

## 3. 상태 읽고 쓰기 — set과 get

> 📎 [Updating State](https://zustand.docs.pmnd.rs/learn/guides/updating-state)

### set — 상태 바꾸기

`set`은 넘긴 값을 기존 상태에 **얕게 합쳐준다(Shallow Merge)**. 바꾸고 싶은 필드만 넘기면 나머지는 그대로다.

```ts
const useStore = create((set) => ({
  name: '강썬더',
  age: 24,
  reset: () => set({ name: '' }), // age는 건드리지 않음
}));
```

이전 값을 기반으로 업데이트할 때는 함수형으로 작성한다.

```ts
// ✅ 이전 값 기반 업데이트
increment: () => set((state) => ({ count: state.count + 1 })),

// ❌ 이렇게 쓰면 오래된 값을 참조할 수 있음 (stale closure)
increment: () => set({ count: count + 1 }),
```

### get — 현재 상태 조회하기

액션 안에서 상태를 먼저 읽어야 할 때 쓴다. 특히 **비동기 작업 중간**에 최신 값이 필요할 때 유용하다.

```ts
const useStore = create((set, get) => ({
  count: 0,
  doubleIfPositive: () => {
    const { count } = get(); // 지금 count가 뭔지 먼저 확인
    if (count > 0) {
      set({ count: count * 2 });
    }
  },
}));
```

---

## 4. Selector — 필요한 것만 구독하기

> 📎 [Auto Generating Selectors](https://zustand.docs.pmnd.rs/learn/guides/auto-generating-selectors)

훅을 호출할 때 **어떤 값을 쓸 건지** 함수로 넘기면, 그 값이 바뀔 때만 리렌더링된다.

```tsx
// ❌ 스토어 전체 구독 — 뭐가 바뀌든 리렌더링
const store = useCountStore();

// ✅ count만 구독 — count가 바뀔 때만 리렌더링
const count = useCountStore((state) => state.count);
```

객체 형태로 여러 개를 한 번에 가져올 때는 주의가 필요하다.

```tsx
// ❌ 매번 새 객체를 만들어 반환 → 값이 안 바뀌어도 항상 리렌더링
const { count, name } = useCountStore((state) => ({
  count: state.count,
  name: state.name,
}));

// ✅ 각각 따로 구독하거나
const count = useCountStore((state) => state.count);
const name = useCountStore((state) => state.name);

// ✅ useShallow 사용 (얕은 비교로 리렌더링 방지)
import { useShallow } from 'zustand/react/shallow';
const { count, name } = useCountStore(
  useShallow((state) => ({ count: state.count, name: state.name }))
);
```

---

## 5. TypeScript와 함께 쓰기

> 📎 [Advanced TypeScript Guide](https://zustand.docs.pmnd.rs/learn/guides/advanced-typescript)

### 방법 1: `create<T>()` — 타입 직접 명시

```ts
interface CountState {
  count: number;
  increment: () => void;
}

const useCountStore = create<CountState>()((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
}));
```

괄호가 두 번인 이유는 TypeScript 한계를 우회하기 위해서인데, 그냥 규칙이라고 외워도 된다.

### 방법 2: `combine` — 타입 자동 추론

인터페이스를 따로 안 써도 된다. 상태와 액션이 분리되어 보기도 좋다.

```ts
import { combine } from 'zustand/middleware';

const useCountStore = create(
  combine(
    { count: 0 },                                          // 상태 (타입 자동 추론)
    (set) => ({
      increment: () => set((state) => ({ count: state.count + 1 })), // 액션
    })
  )
);
```

---

## 6. 미들웨어

기능을 추가할 때 스토어를 미들웨어로 감싼다.

### 6.1 immer — 중첩 객체 편하게 수정하기

> 📎 [Immer Middleware](https://zustand.docs.pmnd.rs/reference/integrations/immer-middleware)

깊이 중첩된 객체를 수정할 때 불변성을 지키는 코드가 지저분해진다. `immer`를 쓰면 직접 수정하듯 쓸 수 있다.

```ts
// ❌ immer 없이
updateNested: () => set((state) => ({
  deep: { ...state.deep, nested: { ...state.deep.nested, count: state.deep.nested.count + 1 } }
})),

// ✅ immer 사용
import { immer } from 'zustand/middleware/immer';

const useStore = create()(
  immer((set) => ({
    deep: { nested: { count: 0 } },
    updateNested: () => set((state) => {
      state.deep.nested.count += 1; // 그냥 직접 수정
    }),
  }))
);
```

> 단순한 1단계 상태라면 immer 없이 쓰는 게 더 깔끔하다.

### 6.2 persist — 새로고침 후에도 상태 유지

> 📎 [Persist Middleware](https://zustand.docs.pmnd.rs/reference/middlewares/persist)

```ts
import { persist } from 'zustand/middleware';

const useAuthStore = create(
  persist(
    (set) => ({
      token: null,
      setToken: (token) => set({ token }),
    }),
    { name: 'auth-storage' } // localStorage에 저장될 키 이름
  )
);
// 새로고침해도 token이 살아있음
```

### 6.3 devtools — Redux DevTools 연동

> 📎 [Devtools Middleware](https://zustand.docs.pmnd.rs/reference/middlewares/devtools)

크롬 확장 프로그램 Redux DevTools로 상태 변화를 추적하고 되돌릴 수 있다.

```ts
import { devtools } from 'zustand/middleware';

const useStore = create()(
  devtools(
    (set) => ({
      count: 0,
      increment: () => set((state) => ({ count: state.count + 1 }), false, 'increment'),
      //                                                                     ↑ DevTools에 표시될 액션 이름
    }),
    { name: 'CountStore' }
  )
);
```

---

## 7. subscribe — 리렌더링 없는 구독

> 📎 [GitHub README](https://github.com/pmndrs/zustand#transient-updates-for-often-occurring-state-changes)

상태가 바뀔 때 UI 말고 **다른 무언가**를 처리하고 싶을 때 쓴다. 훅과 달리 리렌더링을 일으키지 않는다.

```ts
useEffect(() => {
  const unsub = useCountStore.subscribe(
    (state) => state.count,
    (count) => {
      // count가 바뀔 때 실행되지만 리렌더링은 없음
      localStorage.setItem('count', String(count));
    }
  );
  return unsub; // 언마운트 시 구독 해제
}, []);
```

리스너 안에서 React 상태를 바꾸면 결국 리렌더링이 발생하므로, localStorage 저장이나 외부 라이브러리 제어처럼 **UI와 무관한 작업**에만 쓴다.

---

## 8. Q&A

**Q) Provider도 없는데 어떻게 전역으로 동작하나요?**

A) 
- Zustand 스토어는 모듈 수준의 변수로 존재한다. 
- JS 모듈은 한 번 로드되면 앱 전체에서 같은 인스턴스를 공유하기 때문에, 어느 컴포넌트에서 `import` 해도 같은 스토어를 바라보게 된다.

<br>

**Q) selector 없이 그냥 쓰면 안 되나요?**

A. 
- 동작은 한다. 하지만 selector 없이 `useStore()` 전체를 구독하면 스토어의 어떤 값이 바뀌어도 해당 컴포넌트가 리렌더링된다. 
- 성능이 중요한 리스트 화면에서는 꼭 selector를 써야 한다.

<br>

**Q) `set`할 때 함수형으로 써야 하는 이유가 뭔가요?**

A) 
- 연속으로 여러 번 `set`을 호출하거나 비동기 상황에서는, 변수로 캡처된 값이 이미 오래된 값일 수 있다. 
- `set(state => ...)` 형태로 쓰면 Zustand가 항상 최신 상태를 `state`로 넘겨주기 때문에 안전하다.

<br>

**Q) immer를 쓰면 불변성을 신경 안 써도 되나요?**

A) 
- immer가 내부적으로 처리해주기 때문에 직접 수정하듯 써도 된다. 
- 단, immer가 관리하는 `draft` 객체 안에서만 그렇고, `draft` 밖에서 기존 참조를 직접 바꾸는 건 여전히 안 된다.

<br>

## 9. 참고 자료

- [Zustand 공식 문서](https://zustand.docs.pmnd.rs/learn/getting-started/introduction)
- [HEROPY.DEV — Zustand 핵심 정리](https://www.heropy.dev/p/n74Tgc)