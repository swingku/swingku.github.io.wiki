# 6/15일 1주차
## 수업 커리큘럼 - http://eastflag.co.kr
1. git, 컨버런스, ?? 등 써봐라 대부분의 회사가 사용한다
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
    1. class 컴포넌트는 메모리 사용이  function 보다 큼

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




