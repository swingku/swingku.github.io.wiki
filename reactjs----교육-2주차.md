# 6/22일 2주차
## 수업 커리큘럼 - http://eastflag.co.kr


1. HMR(Hot Module Replacement)
    - 수정된 내용을 바로 확인하는 기능

1. html-webpack-plugin , webpack-dev-server 두가지 플러그인으로 개발환경 구성
    ```
    npm i -D html-webpack-plugin
    npm i -D webpack-dev-server
    
    ```

1. 번들러를 설치하는 이유
    - 기존의 css 등 style파일을 링크로 연결할 경우 글로벌로 적용됨, 모듈로 만들어서 사용
    - sass 등 브라우저가 기본적으로 이해하지 못 하는 언어로 작성되는 파일등을 컴파일을 해야됨
    - 스타일 모듈은 특정 스코프로 적용할 수 있다.
    
1. webpack의 중요한 3가지
    1. entry
    1. output
    1. module
1. sass는 .sass , .scss 두종류의 파일
    - .scss는 기존 css 문법을 사용가능
    - 기존 css문법은 `body div {}`처럼 띄어쓰기로 부모 자식관계를 표현하는데, scss는 `body { div {} }`로 내부에 트리형태로 표현
1. create-react-app에서 scss를 적용하려면 node-sass를 설치해야됨

1. CommonJS 스펙, ES6 모듈화
    - 요즘에는 잘 쓰이지 않음, 타입script 방식 또는 es6 등 다른 방식으로 모듈화 작업진행
    - exports: 배포, require: 사용
    - exports.변수명 => 개별 모듈화(named export)
        ```javascript
        export var area = function(r){
          return Math.PI * r * r;
        }; // 1번 방식 - ES6 방식

        exports.area = function(r) {
          return Math.PI * r * r;
        }; // 2번 방식 - commonjs 방식
        ```
    - named import: {} 안에 이름 명시, 이름을 임의로 변경불가능
        ```javascript
        import {area, circumference} from './js/circle';
        ```
    - module.exports => 전체를 모듈화(default export)
        ```javascript
        module.exports = {
          bulk: function (x) {
            return x * x * x;
          }
        }; // 1번 방식 - commonjs 방식
        export default function cube(x) {
          return x * x * x;
        }; // 2번 방식 - ES6 방식
        ```
    - default import: {} 없이 명시, 이름을 임의로 변경가능
        `import aaa from './js/cubic';`
        
1. git 사용
    1. git의 저장소는 local에 존재 / svn은 remote에 저장소가 존재
    1. git은 stage(index) 영역과 commit 영역 두가지 저장소가 존재
    1. 변경사항은 snapshot으로 저장
        
    ![git](https://img1.daumcdn.net/thumb/R1920x0/?fname=http%3A%2F%2Fcfile5.uf.tistory.com%2Fimage%2F2744C73956E309431125B7)

1. 아마존 서버 => 수만명 이상 수용하는 고가용성 클라우드 서버를 필요로 할때
    1. nginx -> 초당 만명 정도 수용가능 
    1. 앞단 - cloudfront
    1. 뒤 정적 : S3  // 동적 : (/api) ELB - (EC2 등)

1. [로드맵](http://eastflag.co.kr/%EA%B0%9C%EB%B0%9C%EC%9E%90-%EB%A1%9C%EB%93%9C%EB%A7%B5/)    
    1. TypeScript => 생산성 등 최근 높은 평가를 받는 스크립트언어
    1. http://reactivex.io/  -> RxJS 등 
        - 특징 : 기존 단일 이벤트 형식이 아닌 이벤트를 시간단위로 나눠서 사용하는 방식???
    ![로드맵](https://cdn-images-1.medium.com/max/1200/1*V7TMAzvhW7_cn9FbkKqOcQ.png)

1. 루틴
    1. 부모가 콜백 function  작성
    1. props로 내리기
    1. 자식이 props의 콜백 function 사용



1. controlled 컴포넌트
    1. 입력받는 값을 처리하는 컴포넌트?
    1. 모델데이터(react에서 state(시간에 따라 변하는 데이터))
        - angular는 2-way binding으로 모델데이터-뷰 관계에서 서로가 변하면 영향을 주는 방식
        - react는 1-way binding으로 모델데이터->뷰 관계로 모델데이터에서 뷰에 영향을 주는 방식

1. SPA 개발의 주의사항
    1. 페이지 리로딩을 주의
        - form submit, a태그의 하이퍼링크 등의 이동기능을 막아놔야함
        
1. react lifecycle method 활용
    - `componentDidMount()` : DOM이 렌더링 된 직후에 호출되는 라이프사이클 메소드
        - 용도 : 네트워크 호출, 3rd party 라이브러리 호출
    - `componentWillUnmount()` : DOM이 파괴직전 호출되는 라이프사이클 메소드
        - 용도 : 리소스 해제 등
    - angular 에서는 conditional 랜더링 => hg_if, v_if 메소드를 이용
    - 화면에 랜더링되는 변수들은 state로 관리해야 됨

1. 얕은 복사(shallow copy) and 깊은 복사(deep copy)
    - 얕은 복사는 같은 주소를 할당해서 같은 값을 바라보게 하는 작업
    - 깊은 복사는 새로운 주소에 값을 복사해서, 새로운 주소를 할당하는 작업
    - 'book.price'에서 '.'은 referece 연산자로 사용
    
    1. destructing assignment: 배열할당, 객체할당, 나머지 연산자, 기본값설정 등