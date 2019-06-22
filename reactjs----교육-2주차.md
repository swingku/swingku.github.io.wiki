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

