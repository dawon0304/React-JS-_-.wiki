Welcome to the React-JS-_- wiki!
### Props의 헷갈리지 말아야 하는 부분 💥
function App의 Btn onClick = { changeValue } 는 이벤트 리스너를 붙인것이 아닌, 컴포넌트에 onClick이라는 props를 전달한 것이다. 여기서 onClick은 단순히 props의 이름이다. <br/>
결국 컴포넌트에 onClick이벤트리스너를 붙이고 싶다면 해당 컴포넌트의 props로 이벤트 리스너를 보내고, 그걸 받아오면 해당 컴포넌트의 최상단 엘리먼트에 onClick 이벤트리스너를 붙이면 된다.
<br/>
<br/>
즉, 컴포넌트에는 HTML element처럼 속성을 지정해줄 수 없다. 컴포넌트에 그러한 행위를 하는것은 그저 props를 전달해주는 것 분이다.
