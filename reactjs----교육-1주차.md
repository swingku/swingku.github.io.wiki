# 6/15일 1주차
## 수업 커리큘럼 - http://eastflag.co.kr
1. git, 컨버런스, 지라 - 3가지 ?? 등 써봐라 대부분의 회사가 사용한다
1. React element
1. react 코어 라이브러리를 호출할때,  페이징 방식으로 로딩시 마지막에 호출하지 않으면 오류 발생, 순서대로 실행해서 의존성 때문에 마지막에 호출
1. jetbrain의 webstorm 툴 사용
1. React.createElement(태그명, attr를 json으로 | null, 노드)
   - `type: keyof ReactHTML, props?: ClassAttributes<T> & P | null, ...children: ReactNode[]): DetailedReactHTMLElement<P, T>;`
   - 타입스크립트 -> "변수명: 타입" // 기존 -> "타입 변수명"
       1. '...' 연산자 -> 나머지 연산자
1. createElement로 리턴하는 건, js 객체를 리턴 -> 실제 dom을 리턴하는게 아니라, dom에 매핑되는 js 객체를 리턴
1. 리액트는 dom을 직접 다루는게 아니라, 매핑되는 js 객체를 다뤄서 메모리상 작업이 진행됨으로 속도가 빠르다.
1. const는 es6에서 나온 , var은 global scope로 선언되는 문제점, const는 지역 scope와 final 속성으로 한번 할당이후 변경 불가
    1. const와 let의 차이는 한번 할당, 여러번 할당의 차이??
1. 1주차 과제 - [과제 까페](https://cafe.naver.com/ng2spring)
1. jsx문법에서는 `<h1></h1>` 같이 무조건 닫아야 한다. 실제 dom이 아니기 때문에, img, input 등 전부다.
1. babeljs의 역할
    1. jsx를 createElement형태로 변환해주는 라이브러리
    1. `const title = <h1 id='main-title' title='this is a title'> my first react element </h1>;` 형태로 jsx문법을 사용하고, babel를 사용하면, createElement형태로 변환해준다.
1. jsx expression -> jsx의 children에 javascript를 넣을때 사용
    1. `const id = 'main-title';
const propTitle = 'this is a Title';
const title = <h1 id={id} title={propTitle}> my first react element </h1>;
const desc = <p>this is a Description</p>;
const header = <header> {title} {desc} </header>;` => 'title'같이 중괄호안에 javascript 변수명을 넣음
    1. css등 예약어 때문에 class는 className으로 입력
    1. 주석처리는 `{/* 주석 */}`으로 `{/* */}`
1. function component, class component
    1. 시간에 따른 변화가 있는 경우 class 컴포넌트를 사용
    1. class 컴포넌트는 메모리 사용이  function 보다 큼, class component는 new 생성자 만 사용

```javascript
// let circleArea = function(pi, r) {
//   let area = pi * r * r;
//   return area;
// };
// let circleArea = (pi, r) => {
//   let area = pi * r * r;
//   return area
// };
let circleArea = (pi, r) => pi * r * r;

// 위는 함수 표현식이다. 익명함수 부분을 애로우 펑션으로 바꾸시오
// 익명 함수 => 애로우 펑션으로 전환 가능
// function을 없애고 입력 파라메터와 중괄호 사이에 애로우를 삽입
// 중괄호가 한줄이면 중괄호 생략 가능, return도 생략가능

let result = circleArea(3.14, 3);

console.log(result); //실행 결과 "28.26"
```
1. arrow(=>) function
    - 익명 함수 => 애로우 펑션으로 전환 가능, function을 없애고 입력 파라메터와 중괄호 사이에 애로우를 삽입
    - 중괄호가 한줄이면 중괄호 생략 가능, return도 생략가능
    - json을 리턴할려면, {}로 감싸야한다.
1. 생성자 함수 - 일반 function은 camelcase 로 생성자는 대문자로 시작하는 형태(파스칼 case)가 원칙
    - 생성자 함수로 사용시
        - 내부적으로 자기자신을 가리키는 this가 생성
        - 리턴문이 없다면 this가 리턴
        - 만약에 리턴문이 있더라도 json 형태가 아니면 this가 리턴
1. js에서 객체를 생성하는 방법
    1. new => `var person1 = new Person();`
    1. 리터럴객체 => `var person1 = {arms: 2, legs: 2};`

1. global this 등 this를 용도에 따라 기억하기
1. 중요 생각하고 기억하기
    - Q: function component는 함수 호출인가? 생성자함수를 호출한것인가?
    - Q: class component 생성자 함수를 호출한것인가?
1. function component
    1. 파스칼case => native DOM과 차별화를 하기 위해
    1. react element를 리턴해야됨. -> jsx를 리턴하는 방식으로 사용
    1. 랜더링
        1. Header 펑션 컴포넌트를 호출한다.
        1. 만일 속성이 있다면 속성을 json으로 전달한다.
        1. name=”ldk” 라면 {name: ‘ldk’} 가 펑션호출시 파라메터로 전달된다.
```javascript
const Header = () => (
  <header className="header">
    <h1 className="h1">ScoreBoard</h1>
    <span className='stats'>Players: 1</span>
  </header>
);
const Player = () => (
  <div className="player">
    <span className="player-name">
      LDK
    </span>
    <Counter/>
  </div>
);
const Counter = () => (
  <div className="counter">
    <button className="counter-action decrement"> - </button>
    <span className="counter-score">35</span>
    <button className="counter-action increment"> + </button>
  </div>
);
const App = () => (
  <div className="scoreboard">
    <Header/>
    <Player/>
  </div>
);
ReactDOM.render(<App/>, document.getElementById('root'));

```
1. reconciliation : 다시 랜더링? / composition : 포함하는 상속?

1. state - 자식의 state 값을 부모에게 넘겨주는 리프팅 업, 부모는 자식들의 state 값들로 로직을 구현
1. element의 props 값들은 유니디렉션으로 부모에서 자식으로 값이 흐르고, 반대는 X 
    - 자식은 부모의 props 값을 바꾸면 일치하지 않는 상태가 생길수 있기 때문에 변경하지 않음.
    - 자식이 부모의 props 값을 바꾸고 싶으면, redux를 이용해서 변경??
1. `const {title, totalPlayers} = props; // destruct assignment` (es6)
    - 오른쪽의 json을 해체해서 왼쪽의 name에 해당하면 값을 할당, 없으면 undefined
1. 자바스크립트 Array 메서드 map 과 forEach의 차이점 
    - forEach는 루프만 돌아가고, map은 루프후 새로운 배열을 리턴 // map의 새로운 배열을 리턴하는 점이 중요

1. state 값을 변경
```javascript

const Header = (props) => {
  console.log(props);
  const {title, totalPlayers} = props; // destruct assignment
  return (
    <header className="header">
      <h1 className="h1">{ props.title}</h1>
      <span className='stats'>Players: {props.totalPlayers }</span>
    </header>
  );
};
const Player = (props) => (
  <div className="player">
    <span className="player-name">
      <button className="remove-player" onClick={ () => props.removePlayer(props.id) }> X </button>
      {props.name}
    </span>
    <Counter score={props.score}/>
  </div>
);
//class component
class Counter extends React.Component {

  constructor(){
    super();
    this.state = {
      score: 0,
      time: 10,
    };
  }
  // arrow function 안에 있는 this는 lexical this로써 자기자신을 가리키게 된다.
  handleScore = (delta) => {
    // console.log('incrementScore', this);
    // setState를 호출해야만 UI 랜더링이 된다. setState는 비동기 방식으로 진행
    // 이전 상태에 따라 현재 상태를 업데이트 작업을 해야한다.
    // this.setState({score: this.state.score + 1}); // 비동기 방식으로 직접 값을 넣는 형태
    this.setState(prevState => {
      return { score: prevState.score + delta, };
    })
  };
  render() {
    return (
      <div className="counter">
        <button className="counter-action decrement" onClick={ () => this.handleScore(-1) }> - </button>
        <span className="counter-score">{this.state.score}</span>
        <button className="counter-action increment" onClick={ () => this.handleScore(1) }> + </button>
      </div>
    );
  }
}

//function component
// const Counter = (props) => (
//   <div className="counter">
//     <button className="counter-action decrement"> - </button>
//     <span className="counter-score">{props.score}</span>
//     <button className="counter-action increment"> + </button>
//   </div>
// );


class App extends React.Component {
  state = {
    players: [
      {name:'LDK', score:30, id:1},
      {name:'KKK', score:50, id:2},
      {name:'KWK', score:60, id:3},
      {name:'LGK', score:20, id:4},
      {name:'POP', score:100, id:5},
    ],

  };
  handleRemovePlayer = (id) => {
    this.setState(prevState => ({
      players: prevState.players.filter(item => item.id !== id),
    }));
    console.log('remove', id);
  };
  render() {
    return (
      <div className="scoreboard">
        <Header title="My score board" totalPlayers={this.state.players.length} />
        {
          this.state.players.map(player =>
            <Player name={player.name} score={player.score} id={player.id} key={player.id} removePlayer={this.handleRemovePlayer} />
          )
        }
      </div>
    );
  }
}
// const App = (props) => (
//   <div className="scoreboard">
//     <Header title="My score board" totalPlayers={props.initialPlayers.length} />
//     {
//       props.initialPlayers.map(player =>
//         <Player name={player.name} score={player.score} key={player.id} />
//       )
//     }
//   </div>
// );
ReactDOM.render(<App />, document.getElementById('root'));
```
1. Create React App
    1. `npx create-react-app scoreboard` = `npm install -g create-react-app` + `create-react-app scoreboard`
        - npx create-react-app - 최신버전의 create-react-app을 받아서 scoreboard 프로젝트를 생성해라
        - npm - create-react-app 를 받아서 설치한 후 scoreboard 프로젝트를 생성해라.
1. CommonJS 스펙의 모듈 가져오기
    - `var _ = require('lodash');`
