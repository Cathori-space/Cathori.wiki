> 작성자: 이정훈
>
> 작성일: 2026-05-10

---

## 1. 핵심 컴포넌트 개요

React Native에는 HTML 태그 대신 **내장 핵심 컴포넌트**를 사용한다. 따라서 모두 `react-native`에서 import 필요하다.

|RN 컴포넌트|역할|웹 대응|
|---|---|---|
|`<View>`|컨테이너 (레이아웃 담당)|`<div>`|
|`<Text>`|텍스트 표시|`<p>`, `<span>`|
|`<TextInput>`|사용자 텍스트 입력|`<input>`|
|`<Button>`|버튼|`<button>`|
|`<Image>`|이미지|`<img>`|
|`<ScrollView>`|스크롤 가능한 컨테이너|overflow: scroll|
|`<FlatList>`|최적화된 동적 목록|—|
|`<Pressable>`|터치 이벤트 처리|onClick 래퍼|
|`<Modal>`|모달 오버레이|—|

### 모든 컴포넌트에서 직접 import 필요

```jsx
// ❌ 웹처럼 자동으로 사용 불가
function GoalItem() {
  return <View><Text>...</Text></View>; // View, Text 에러!
}

// ✅ 사용하는 컴포넌트마다 직접 import
import { View, Text, StyleSheet } from 'react-native';

function GoalItem({ text, id, onDeleteItem }) {
  return (
    <View style={styles.goalItem}>
      <Text style={styles.goalText}>{text}</Text>
    </View>
  );
}
```

Reavt Native에서 쓰는 `View`, `Text`와 같은 컴포넌트들은 `div`와 같은 기본 내장 컴포넌트들이 아니다.


 > **View와 Text의 핵심 차이**
 > 
 > `<View>`는 컨테이너 역할만 한다. 텍스트 출력은 반드시 `<Text>` 사용
 > 
 > ```
 > ERROR  Text strings must be rendered within a <Text> component.
 > ```
 >  
 > 
 > ```jsx
 > // ❌ 오류: View 안에 텍스트 직접 입력 불가
 > <View>Hello World</View>
 > 
 > // ✅ 반드시 Text로 감싸야 함
 > <View>
 >   <Text>Hello World</Text>
 > </View>
 > ```


### Button 사용법

```jsx
// Button은 자체 닫는 태그 + title 프로퍼티
<Button title="로그인 하기" onPress={handlePress} color="#5e0acc" />
```

> **`Button`의 스타일링 제한사항**
> - `Button`은 `style` 프로퍼티를 지원하지 않기 때문에 `color` 프로퍼티만으로 색상 변경 가능
> - 더 많은 커스터마이징이 필요하면 `Pressable`로 직접 구현

### Image 사용법

```jsx
import { Image } from 'react-native';

// ❌ 웹처럼 문자열 경로 사용 불가
<Image source="assets/images/login.png" />

// ✅ require() 함수 사용 필수
<Image source={require('../assets/images/login.png')} style={styles.image} />
```

📖 공식 문서: [Core Components](https://reactnative.dev/docs/components-and-apis)

<br>

## 2. 스타일링

React Native에는 CSS 파일이 없다. 따라서 JavaScript 객체로 스타일을 정의한다.

### 두 가지 방법

```jsx
// 방법 1: 인라인 스타일
<Text style={{ margin: 16, color: 'red' }}>텍스트</Text>

// 방법 2: StyleSheet 객체 (권장)
import { StyleSheet } from 'react-native';

const styles = StyleSheet.create({
  goalItem: {
    margin: 8,
    padding: 8,
    borderRadius: 6,
    backgroundColor: '#5e0acc',
    color: 'white',  // ← 이 색상은 Text에는 적용 안 됨 (상속 없음!)
  },
  goalText: {
    color: 'white',  // ← Text 컴포넌트에 직접 설정해야 함
  }
});
```

### CSS와의 핵심 차이점

|항목|CSS|React Native|
|---|---|---|
|스타일 파일|`.css` 파일|JavaScript 객체|
|프로퍼티명|`background-color`|`backgroundColor` (camelCase)|
|상속(Cascade)|✅ 부모 → 자식|❌ 없음|
|단위|`px`, `em`, `%` 등|숫자(px) 또는 문자열(`'80%'`)|
|`border`|단축 속성 사용|`borderWidth`, `borderColor` 분리|

**StyleSheet 사용을 권장한다. 다음과 같은 효과를 얻는다.**
 - JSX 코드와 스타일 코드 분리 → 가독성 향상
 - 스타일 재사용 가능
 - 자동 완성 및 유효성 검사 지원 (잘못된 프로퍼티 → 경고)

**React와 다른 React Native의 스타일 상속**

```jsx
// ❌ View에 설정한 color가 Text에 적용되지 않음
<View style={{ color: 'white' }}>
  <Text>이 텍스트는 흰색이 아님</Text>
</View>

// ✅ Text에 직접 설정해야 함
<View style={styles.goalItem}>
  <Text style={styles.goalText}>이 텍스트가 흰색</Text>
</View>
```

React Native에서는 스타일 상속이 안 된다!

<br>

> ⚠️ **Android emulator에서 borderWidth 오류** 
> - Android emulator에서 borderWidth 지정 시, 테두리 전부가 인식이 안 될 수도 있다. 그때는 borderBottomWidth 같이 명시적으로 한 번 더 지정해주자

> ⚠️ **Android emulator에서 borderColor 오류**
> - Android emulator에서 borderColor에서 색상 지정시 Hex코드로 하면 인식이 안 될 수도 있다. 그럴 땐 `#cccccc` 말고 `lightgrey`와 같은 시스템 표준 언어로 지정해주자

📖 공식 문서: [Styling](https://reactnative.dev/docs/style) | [Colors](https://reactnative.dev/docs/colors)

<br>

## 3. 레이아웃 & Flexbox

### React Native Flexbox의 핵심 특징

|항목|웹 CSS|React Native|
|---|---|---|
|기본 활성화|❌ (display: flex 필요)|✅ **모든 View에 기본 적용**|
|기본 방향|row (가로)|**column (세로)**|

> **React 웹과 다르게 React Native 앱 개발 시에는 flex가 화면 요소 배치의 기본 속성**

### 주요 Flexbox 프로퍼티

```jsx
const styles = StyleSheet.create({
  container: {
    flex: 1,                    // 사용 가능한 공간 전부 차지
    flexDirection: 'column',   // 'row' | 'column' | 'row-reverse' | 'column-reverse'
    justifyContent: 'center',  // 주축(Main Axis) 정렬
    alignItems: 'center',      // 교차축(Cross Axis) 정렬
  },
  child: {
    flex: 1,  // 숫자로 상대적 공간 배분
  },
})
```

**축(Axis) 개념**

```
flexDirection: 'row'    → 주축: 가로(←→), 교차축: 세로(↑↓)
flexDirection: 'column' → 주축: 세로(↑↓), 교차축: 가로(←→)
```

**justifyContent / alignItems 값**

|값|효과|
|---|---|
|`flex-start`|시작 지점에 모음|
|`flex-end`|끝 지점에 모음|
|`center`|가운데 정렬|
|`space-between`|요소 사이에 균등 간격|
|`space-around`|요소 주변에 균등 간격|
|`stretch`|교차축 방향으로 늘림 (alignItems 기본값)|


**flex 숫자로 공간 배분**

```jsx
// inputContainer: 전체 높이의 1/6
// goalsContainer: 전체 높이의 5/6
<View style={{ flex: 1, flexDirection: 'column' }}>
  <View style={{ flex: 1 }}> {/* 1/(1+5) */}
    {/* 입력란 */}
  </View>
  <View style={{ flex: 5 }}> {/* 5/(1+5) */}
    {/* 목록 */}
  </View>
</View>
```

> **부모 컨테이너의 `flex: 1`  설정의 중요성**
> - 부모에게 `flex: 1`이 없다면, 부모는 자식들을 겨우 감쌀 정도의 최소 높이만 가짐
> - 이 상황에서는 자식들이 남는 공간을 등분하려 해도 부모의 크기가 너무 작아서 **나눠 가질 '남는 공간' 자체가 0**
> - 따라서 `flex: 1`을 외부 컨테이너에 설정해야 내부 자식들이 공간을 나눠 가질 수 있음
> - 외부 컨테이너에 flex가 없으면 내부 flex 설정이 무의미

**`flex` 프로퍼티의 적용 범위**
- flex프로퍼티는 자식 컨테이너한테까지만 영향을 미친다.

**주축과 교차축의 공간지분 차이**
- 교차축은 자식들끼리 공간 경쟁을 하지 않기에 부모가 `stretch`로 한꺼번에 늘릴 수 있다.
- 하지만 주축은 자식들이 일렬로 공간을 나눠 써야 하기에 각 자식이 `flex`로 자기 지분을 직접 결정해야 한다.

📖 공식 문서: [Flexbox](https://reactnative.dev/docs/flexbox)

<br>

## 4. 이벤트 처리 & 상태 관리

### 이벤트 처리 방식

```jsx
// TextInput — 텍스트 변경 이벤트
<TextInput
  onChangeText={goalInputHandler}  // onClick ❌, onChangeText ✅
  value={enteredGoalText}          // 양방향 바인딩
  placeholder="Your goal..."
/>

// Button — 탭 이벤트
<Button
  title="Add Goal"
  onPress={addGoalHandler}  // onClick ❌, onPress ✅
/>
```

> **모바일 앱에서는 "클릭"이 아니라 "탭/프레스" → `onClick` 대신 `onPress`.**

### 상태 관리 (웹 React와 동일!)

```jsx
import { useState } from 'react'; // 'react'에서 import (react-native 아님)

function App() {
  const [enteredGoalText, setEnteredGoalText] = useState('');
  const [courseGoals, setCourseGoals] = useState([]);

  function goalInputHandler(enteredText) {
    setEnteredGoalText(enteredText); // TextInput이 자동으로 값 제공
  }

  function addGoalHandler() {
    // 이전 상태 기반 업데이트 시 함수형 업데이트 사용 (권장)
    setCourseGoals((currentGoals) => [
      ...currentGoals,
      { text: enteredGoalText, id: Math.random().toString() },
    ]);
    setEnteredGoalText(''); // 입력란 초기화
  }
}
```

 **리스트 전달 방식 vs 상태 업데이트 함수에 함수를 전달하는 방식**
 - 데이터 객체로 전달 시에 동시에 접근하면 데이터 불일치가 발생할 수 있다.
 - **상태 업데이트의 비동기적 특성으로 인해 발생할 수 있는 데이터 불일치를 방지하고, 
   리액트가 보장하는 가장 최신의 이전 상태를 안전하게 참조하여 레이스 컨디션이나 클로저 문제 없이 상태의 무결성을 유지하기 위함이다.**

### 목록 렌더링 (map 사용)

```jsx
// 배열 → JSX 변환 (웹과 동일)
{courseGoals.map((goal) => (
  <View key={goal.id}>
    <Text>{goal.text}</Text>
  </View>
))}
```

키 값 전달 안 하면 다음과 같은 오류 발생

```
ERROR  Each child in a list should have a unique "key" prop.%s%s See https://react.dev/link/warning-keys for more information. 
```

<br>

## 5. 리스트 컴포넌트: ScrollView vs FlatList

### ScrollView — 간단하지만 비효율적

```jsx
import { ScrollView } from 'react-native';

// 모든 자식 항목을 처음부터 전부 렌더링
// → 항목이 많으면 성능 저하
<ScrollView>
  {courseGoals.map((goal) => ( ... ))}
</ScrollView>
```

- **사용 예시:** 분량이 정해진 콘텐츠 (기사, 설명문 등)

### FlatList — 최적화된 동적 목록

```jsx
import { FlatList } from 'react-native';

// 화면에 보이는 항목만 렌더링
// 스크롤 시 추가 렌더링 (Lazy Loading)
<FlatList
  data={courseGoals}
  renderItem={(itemData) => (
    <GoalItem text={itemData.item.text} id={itemData.item.id} />
  )}
  keyExtractor={(item, index) => item.id}  // 고유 키 추출
/>
```

무한 스크롤 방식으로 이해하면 된다.

### FlatList key 관리 두 가지 방법

```jsx
// 방법 1: 데이터 객체에 key 또는 id 프로퍼티 포함 (자동 인식)
setCourseGoals([...currentGoals, { text: '...', key: 'unique-id' }]);

// 방법 2: keyExtractor 프로퍼티 사용 (id 등 다른 이름도 가능)
<FlatList
  keyExtractor={(item) => item.id}
  ...
/>
```

> **동적 목록에는 무조건 `FlatList`를 쓰자. `ScrollView`는 항목이 늘어날수록 앱 속도가 저하됨**

📖 공식 문서: [FlatList](https://reactnative.dev/docs/flatlist) | [ScrollView](https://reactnative.dev/docs/scrollview)

<br>

## 6. 컴포넌트 분리 및 & Props

### 프로젝트 구조

```
project/
├── App.js               ← 루트 컴포넌트
└── components/
    ├── GoalItem.js      ← 목록 아이템 컴포넌트
    └── GoalInput.js     ← 입력 컴포넌트
```

### 부모 → 자식 데이터 전달 (props)

```jsx
// App.js (부모)
<GoalItem
  text={itemData.item.text}
  id={itemData.item.id}
  onDeleteItem={deleteGoalHandler}  // 함수도 props로 전달
/>

// GoalItem.js (자식)
function GoalItem({ text, id, onDeleteItem }) { ... }
```

### 함수를 props로 전달하여 자식 → 부모 통신

```jsx
// GoalInput.js (자식) — 입력값을 부모로 올려보내기
function GoalInput({ onAddGoal }) {
  function addGoalHandler() {
    onAddGoal(enteredGoalText); // 부모 함수 호출
  }
}

// App.js (부모)
<GoalInput onAddGoal={addGoalHandler} />
```

<br>


## 7. Pressable 컴포넌트

`TouchableHighlight`, `TouchableOpacity` 등 구 API는 deprecated되었다. 
→ 따라서 **`Pressable`** 사용

### 기본 사용법

```jsx
import { Pressable } from 'react-native';

// 터치 가능한 아이템으로 만들기
<Pressable onPress={props.onDeleteItem.bind(this, props.id)}>
  <View style={styles.goalItem}>
    <Text style={styles.goalText}>{props.text}</Text>
  </View>
</Pressable>
```

### Android 물결 효과 + iOS 터치 피드백

```jsx
<Pressable
  onPress={handlePress}
  android_ripple={{ color: '#5e0acc' }}  // Android 전용 물결 효과
  style={({ pressed }) =>               // iOS: 터치 상태에 따른 스타일
    pressed ? styles.pressedItem : null
  }
>
  ...
</Pressable>
```

```jsx
const styles = StyleSheet.create({
  pressedItem: {
    opacity: 0.5,  // iOS 터치 시 투명도 적용
  },
});
```

`android_ripple` 배치에 따른 차이
- `android_ripple`는 Pressable을 View 내부에 배치해야 아이템 내부에서 물결 효과가 보인다.
- 안쪽 여백(padding)도 View가 아닌 Text에 주어야 물결이 여백까지 채워진다.

> ⚠️ **`android_ripple` [이슈 링크](https://github.com/facebook/react-native/issues/52939)**
> - 최신 안드로이드 버전(API 35+)과 React Native 사이의 호환성 문제로 인해 **기존 `android_ripple` 속성이 화면에 렌더링되지 않는 프레임워크 자체의 결함**이 발생한 상태
> - 해결을 위해선 **`Pressable`의 `style` 함수를 활용해 클릭 시 `opacity`(투명도)를 조절하는 방식**으로 OS 버전과 상관없는 수동 피드백을 구현

---

## 8. Modal 컴포넌트

```jsx
import { Modal } from 'react-native';

// Modal의 visible 상태를 App.js에서 관리
const [modalIsVisible, setModalIsVisible] = useState(false);

// JSX
<Modal
  visible={modalIsVisible}
  animationType="slide"  // 'none' | 'slide' | 'fade'
>
  <GoalInput
    onAddGoal={addGoalHandler}
    onCancel={endAddGoalHandler}
  />
</Modal>

// 버튼으로 모달 열기/닫기
function startAddGoalHandler() { setModalIsVisible(true); }
function endAddGoalHandler() { setModalIsVisible(false); }
```

> **Modal의 내용 자체가 표시 여부를 결정하지 않음 —> 부모 컴포넌트의 `visible` 상태로 제어함**

---

## 9. 플랫폼 차이점 주의사항

### ⚠️ 중요: iOS에서 Text에 borderRadius 미적용

```jsx
// ❌ iOS에서 둥근 모서리 안 됨
<Text style={{ borderRadius: 6 }}>...</Text>

// ✅ View로 감싸면 iOS/Android 모두 동작
<View style={{ borderRadius: 6 }}>
  <Text>...</Text>
</View>
```

### ⚠️ 스타일 상속 없음

부모 View에 설정한 `color`가 자식 Text에 적용되지 않음 → 각 Text마다 직접 스타일 설정 필요.

### android_ripple vs iOS style 함수

```jsx
// 플랫폼별 터치 피드백을 각각 처리해야 함
<Pressable
  android_ripple={{ color: '#dddddd' }}   // Android만
  style={({ pressed }) => pressed ? styles.pressed : null}  // iOS도 처리
>
```

### 앱 전체 배경색 설정 (app.json)

```json
// app.json — Expo가 모든 화면에 자동 적용
{
  "expo": {
    "backgroundColor": "#1e085a"
  }
}
```

---

## 10. 기타 유용한 컴포넌트

### StatusBar (expo-status-bar)

```jsx
import { StatusBar } from 'expo-status-bar';

// 어두운 배경일 때 상태바를 흰색으로 변경
<StatusBar style="light" />
```

### Fragment

```jsx
// 루트 레벨에서 형제 컴포넌트가 필요할 때
return (
  <>
    <View>...</View>
    <StatusBar style="light" />
  </>
);
```

---

## 11. 요약 정리

**핵심 컴포넌트** 

```
View (컨테이너) / Text (텍스트) / TextInput (입력)
Button (클릭) / Image (이미지) / FlatList (목록)
Pressable (터치) / Modal (모달) / ScrollView (스크롤)
```

**스타일링**        

```
StyleSheet.create() 권장
CSS와 유사하지만 다름 — 상속 없음, camelCase
숫자 = px, 문자열 = '%' 등
```


**Flexbox**       

```
모든 View에 기본 활성화 (웹과 다름)
기본 방향: column (웹은 row)
flex / flexDirection / justifyContent / alignItems
```

**이벤트**        

```
onPress (Button, Pressable)
onChangeText (TextInput)
상태 관리는 웹 React와 동일 (useState)
```

**리스트**          
```
ScrollView: 전체 렌더링 (소규모)
FlatList: 지연 렌더링 (동적·대용량 목록)
```

**플랫폼 차이**     
```
iOS: Text에 borderRadius 안 됨 → View로 감싸기
스타일 상속 없음 → 각 요소에 직접 스타일 설정
```

<br>

## 📌 주요 링크 모음

|항목|링크|
|---|---|
|Core Components|https://reactnative.dev/docs/components-and-apis|
|Styling|https://reactnative.dev/docs/style|
|Colors|https://reactnative.dev/docs/colors|
|Flexbox|https://reactnative.dev/docs/flexbox|
|FlatList|https://reactnative.dev/docs/flatlist|
|ScrollView|https://reactnative.dev/docs/scrollview|
|Pressable|https://reactnative.dev/docs/pressable|
|Modal|https://reactnative.dev/docs/modal|
|Image|https://reactnative.dev/docs/image|
|View|https://reactnative.dev/docs/view|