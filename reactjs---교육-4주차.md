# 7/6일 4주차
### 수업 커리큘럼 - http://eastflag.co.kr

1. css를 모듈로 import 하기
    - Scoreboard.css를 import하게 되면 global 영역으로 import가 된다
    ```javascript
    //global 영역으로 import가 된다
    import './Scoreboard.css';

    //해당 css를 scoreboard 페이지에만 영향을 미치도록 모듈로 import 하도록 한다.
    //Scoreboard_scoreboard__11B7R 이런식으로 컴포넌트명_클래스명_xxxx 으로 변경하는 방식으로 local scope 를 적용하게 된다.
    import styles from './Scoreboard.module.css';
 
    <div className={styles.scoreboard}>

    ```

1. promise 패턴
 
    ```javascript
    // 1. promise 개념 : 비동기를 순차적으로 처리한다.
    // 2. promise를 만드는 2가지 방법과 그 차이점 알기
    // 3. promise를 사용하는 방법
     
    // 1)promise 를 만드는 방법 : 생성자함수
    let promise = new Promise(resolve => {
        setTimeout(()=>{
            console.log('async setTimeout');
            resolve('success');
        }, 1000);
    });
    //Promise 생성자안의 펑션은 executor로써 선언과 동시에 실행된다.
    //pending 상태 => resolve 상태 => settled 상태
    promise.then(value=>{
      console.log(value);
    });
    
    //* 비동기 코드를 순차적으로 실행 *//
    new Promise(resolve => {
      setTimeout(()=>{
        console.log('async1');
        resolve('success');
      }, 1000);
    }).then(value=>{
      //Promise를 리턴하여 비동기 작업을 동기식으로 처리한다. setTimeout 같은 비동기를 new Promise로 감싸지 않으면 비동기적으로 동작한다.
      console.log(value);
      return new Promise(resolve => {
        //비동기 코드
        setTimeout(()=>{
          console.log('async2');
          resolve('async2 success');
        }, 1000);
      });
    
    }).then(value=>{
      console.log(value);
    });
    ```
1. async/await 패턴
    1. async는 함수앞에 사용되어 함수를 비동기로 만든다.
    1. async는 반드시 await와 같이 사용하여야 한다.
    1. await 뒤에는 Promise가 와야하고, Promise가 그 결과를 리턴할때까지 기다린다.

1. axios - http 를 호출하기 위한 3rd party 라이브러리

1. get/post 차이
    - get은 header만 있고, post는 header와 body가 있다.
    
1. 브라우저 호환성
    - js 호환성 해결 - polyfill 라이브러리로 90%정도는 해결
    - css 호환성 해결 

1. material design - https://material.io/tools/icons/?style=baseline
1. inline 스타일 추가 방법
    - `style={{width: ‘100%’}}` 이렇게 중괄호가 두개 들어가게 되는데 바깥쪽은 JSX expression이고 안쪽은 json 객체이다.
1. 목록에서 Link 연결
    - 목록보기에서 첫번째 클릭하면 제대로 자식 컴포넌트가 보이는데,
    두번째 컴포넌트를 클릭하면 변화가 없다. componentDidMount는 컴포넌트가 생성될때 한번만 불리기 때문이다.
    그래서 componentWilReceiveProps 라이프 사이클을 사용해서 변경된 match가 props로 들어올때 다시 업데이트 해야 한다.
1. React SPA 라우팅 상단으로 스크롤 복원
    - 스크롤 복원방법 
        ```
        componentDidUpdate(){
            window.scrollTo(0,0);
        }
        ```
        을 화면 전환시 넣는 방법으로 스크롤 복원
    - 적용범위를 정하는 부준에서 넣는 위치가 달라짐
    
1. image 업로드 처리
    1. 이미지를 선택하면 바로 비동기로 서버로 전송
    1. 전송된 이미지를 서버에 저장하고 경로를 리턴
    1. 등록할때 이미지의 경로를 등록
    1. 등록하지 않았을때 서버에 남아있는 이미지들을 처리하는 방법(가비지 이미지 처리 방법->까페 참조)
    
1. 크롬 postman
    1. rest api 확인해주는 툴