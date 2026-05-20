
> [디바운싱(Debouncing)과 쓰로틀링(Throttling) — 서상혁 (Tistory)](https://programming119.tistory.com/241) 이거 기준으로 이해하고 추가 학습 정리 하였습니다.

## 📌 목차

1. [[#1. 해당 기법이 필요한 이유]]
2. [[#2. Debounce (디바운스)]]
3. [[#3. Throttle (쓰로틀)]]
4. [[#4. Debounce vs Throttle 비교]]
5. [[#5. 직접 구현 패턴]]
6. [[#6. lodash로 쉽게 쓰기]]
7. [[#7. 상황별 선택 가이드]]
8. [[#8. Q&A — 자주 헷갈리는 것들]]
9. [[#9. 참고 자료]]

---

## 1. 해당 기법이 필요한 이유

스크롤, 키보드 입력, 리사이즈 같은 이벤트는 사용자가 조작하는 동안 **수십~수백 번씩 발생**한다. 이 이벤트마다 API 호출이나 무거운 연산이 붙어있으면 성능이 급격히 저하된다.

```
[사용자가 검색창에 "hello" 입력]
→ h       → API 호출
→ he      → API 호출
→ hel     → API 호출
→ hell     → API 호출
→ hello   → API 호출   ← 이 결과만 필요한데 5번을 호출함
```

**Debounce**와 **Throttle**은 이런 불필요한 함수 실행 빈도를 줄여 성능을 확보하는 기법이다. JS 전용 개념이 아니라, 언어와 플랫폼을 가리지 않는 **프로그래밍 최적화 기법**이다.

> [!note] 주로 Client-side에서 이벤트 발생 시, 자주 쓰는 개념이다

---

## 2. Debounce (디바운스)

> "이벤트가 **끝난 후** 일정 시간이 지나면 딱 한 번 실행한다."

연속으로 발생하는 이벤트를 하나의 그룹으로 묶고, **마지막 이벤트 이후 일정 시간(delay)이 지났을 때** 비로소 함수를 실행한다. 그 사이에 새 이벤트가 오면 타이머를 **리셋**한다.

### 동작 흐름

```
입력:  h --- he --- hel --- hell --- hello
                                          ↓ (입력 종료 후 300ms)
실행:                                  callback("hello")
```

> [!note] Debounce 어원
>
> - 전자공학의 **bouncing** 현상(스위치 접점에서 물리적으로 on/off가 미세하게 반복되는 현상)을 방지하는 데서 유래. 
> - 불필요하게 튀는 이벤트를 막는다는 의미.

---

## 3. Throttle (쓰로틀)

> "이벤트가 아무리 많이 와도 **일정 주기마다** 딱 한 번만 실행한다."

이벤트가 연속 발생하더라도, 설정한 delay 시간 동안은 추가 실행을 막고 **주기적으로 한 번씩** 실행한다. 타이머를 리셋하지 않고, 시간이 되면 무조건 실행한다.

### 동작 흐름

```
입력:  ↓↓↓↓↓↓↓↓↓↓↓↓↓↓↓  (스크롤 연속 발생)
실행:  ↓    ↓    ↓    ↓   (200ms마다 한 번씩만)
```

> [!note] Throttle 어원
> 
> - Throttle은 "압력 조절, 목을 조르다"는 뜻. 수도꼭지를 조여서 물의 흐름을 조절하듯, 이벤트 실행 빈도를 조인다는 이미지.

---

## 4. Debounce vs Throttle 비교

|항목|Debounce|Throttle|
|---|---|---|
|**실행 시점**|이벤트가 멈춘 후 delay 경과 시|일정 주기마다|
|**연속 입력 중 실행 여부**|❌ 실행 안 함 (타이머 계속 리셋)|✅ 주기마다 실행|
|**타이머 처리**|새 이벤트 오면 타이머 리셋|타이머 만료 후 재설정|
|**총 실행 횟수**|1번 (입력 끝난 뒤)|N번 (주기 × 시간)|
|**대표 사용처**|검색 자동완성, 폼 유효성 검사|스크롤 이벤트, 리사이즈|

### 시각적 비교

```
이벤트 발생: ||||||||||||||||||||||||  (연속 입력)

일반:        ||||||||||||||||||||||||  (그대로 다 실행)

Debounce:                            |  (끝난 후 1번)

Throttle:    |    |    |    |    |    (일정 간격으로)
```

---

## 5. 직접 구현 패턴

##### Debounce

```js
function debounce(callback, delay) {
  let timer = null;

  return function (...args) {
    clearTimeout(timer);          // 이전 타이머 취소
    timer = setTimeout(() => {    // 새 타이머 시작
      callback.apply(this, args);
    }, delay);
  };
}

// 사용 예
const handleSearch = debounce((e) => {
  console.log('API 호출:', e.target.value);
}, 300);

document.getElementById('search').addEventListener('keyup', handleSearch);
```

##### Throttle

```js
function throttle(callback, delay) {
  let timer = null;

  return function (...args) {
    if (timer) return;            // 타이머가 살아있으면 무시

    timer = setTimeout(() => {
      callback.apply(this, args);
      timer = null;               // 타이머 초기화 → 다음 실행 허용
    }, delay);
  };
}

// 사용 예
const handleScroll = throttle(() => {
  console.log('스크롤 처리');
}, 200);

window.addEventListener('scroll', handleScroll);
```

> [!important] 💡 두 구현 모두 `setTimeout` / `clearTimeout`이 핵심이다. 
> - Debounce는 **매번 타이머를 리셋**, 
> - Throttle은 **타이머가 없을 때만 새로 등록**하는 것이 차이점

---

## 6. lodash로 쉽게 쓰기

직접 구현 없이 lodash 라이브러리를 쓰면 간단하게 적용할 수 있다.

```bash
npm install lodash
```

```js
import _ from 'lodash';

// Debounce
const handleSearch = _.debounce((e) => {
  console.log(e.target.value);
}, 300);

// Throttle
const handleScroll = _.throttle(() => {
  console.log('스크롤');
}, 200);
```

lodash 내부적으로 throttle은 debounce를 재사용하며 `maxWait` 옵션으로 구현되어 있다. 

`leading` / `trailing` 옵션으로 "첫 번째 실행"과 "마지막 실행" 여부도 제어할 수 있다.

---

## 7. 상황별 선택 가이드

|상황|추천|이유|
|---|---|---|
|검색창 자동완성|**Debounce**|타이핑이 끝난 후 API 1번만 호출하면 됨|
|폼 입력 유효성 검사|**Debounce**|입력 중에는 검사 불필요, 멈춘 후 1번|
|스크롤 이벤트 처리|**Throttle**|스크롤 중에도 주기적 위치 파악이 필요|
|무한 스크롤 (하단 감지)|**Throttle**|실시간으로 위치를 확인해야 함|
|윈도우 리사이즈|**Throttle**|리사이징 중에도 레이아웃 갱신 필요|
|버튼 중복 클릭 방지|**Debounce**|클릭 후 일정 시간 재클릭 무시|

> Cathori 검색 화면에서 키워드 입력으로 공지를 검색할 때 → **Debounce** 적용 권장. 타이핑 중 API를 계속 호출할 필요 없이 입력이 멈춘 후 1번만 호출하면 된다.

---

## 8. Q&A — 자주 헷갈리는 것들

**Q) Debounce와 Throttle의 핵심 차이가 뭔가요?**  
A) 
- **실행 시점**이 다르다. Debounce는 이벤트가 완전히 멈춘 후에 실행하고, Throttle은 이벤트가 계속 발생하는 중에도 일정 주기마다 실행한다. 
- "기다렸다가 한 번" vs "주기적으로 계속"의 차이다.

<br>

**Q) Debounce 적용 후 첫 입력에 즉시 반응하게 하려면?**  
A) 
- lodash의 `_.debounce(fn, delay, { leading: true })` 옵션을 사용하면 첫 번째 이벤트는 즉시 실행하고, 이후 연속 이벤트는 마지막 것만 실행한다.

<br>

**Q) delay를 아주 짧게 주면 Debounce가 Throttle처럼 동작하지 않나요?**  
A) 
- 비슷해 보일 수 있지만 시점이 다르다. Debounce는 이벤트가 멈춰야 실행되므로, 연속 입력 중에는 아무리 delay가 짧아도 실행되지 않는다. 
- Throttle은 입력 중에도 주기마다 실행된다는 점에서 근본적으로 다르다.

<br>

**Q) React에서는 어떻게 쓰나요?**  
A) 
- `useCallback`과 함께 써야 컴포넌트 리렌더링 시 함수가 재생성되지 않는다. 또는 `useMemo`로 감싸서 사용한다.

```js
const handleSearch = useCallback(
  debounce((value) => {
    // API 호출
  }, 300),
  []
);
```

<br>

**Q) 타이머를 클리어하지 않으면 어떻게 되나요?**  
A) 
- 이전 타이머가 계속 쌓여 메모리 누수가 발생하거나, 이전 이벤트의 콜백이 예상치 못한 타이밍에 실행될 수 있다. 
- 컴포넌트 언마운트 시 `clearTimeout(timer)`로 정리하는 것이 좋다.

---

## 9. 참고 자료

- [Throttle와 Debounce 개념 정리하기 — 박성룡 (Medium)](https://pks2974.medium.com/throttle-%EC%99%80-debounce-%EA%B0%9C%EB%85%90-%EC%A0%95%EB%A6%AC%ED%95%98%EA%B8%B0-2335a9c426ff)
- [디바운싱(Debouncing)과 쓰로틀링(Throttling) — 서상혁 (Tistory)](https://programming119.tistory.com/241)
- [lodash debounce 문서](https://lodash.com/docs/4.17.15#debounce)
- [lodash throttle 문서](https://lodash.com/docs/4.17.15#throttle)