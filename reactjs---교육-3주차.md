# 6/29일 3주차
## 수업 커리큘럼 - http://eastflag.co.kr


1. Javascript - Object.assign() 사용하여 deep copy하기
    - 
    ```javascript
    let book = {title: "인사이드 자바스크립트", price: 18000};
    let copyBook = Object.assign({}, book, {title:"abcd", a:"aaa", b:1000});
    // 2-2 es6 spread 연산자(...)를 사용하여 deep copy 하기
     // 나머지 연산자(...) , es6 spread 연산자(...)
     
    let copyBook2 = {...book, ...{a:"aaa", b:1000}};
    ```
    - 여러개를 한 target에 넣는것이기 때문에 중복된 key는 허용하지 않아서, 같은 key값이면 value는 대체됨
    
1. Optimize
    1. PureComponent
        - function 컴포넌트를 사용할때는 해당 컴포넌트를 사용하는 곳의 값이 변하면 전부 다시 랜더링함.
        - class 컴포넌트를 React.PureComponent를 사용하면, 원하는 컴포넌트만 랜더링
    1. shouldComponentUpdate
        ```javascript
        shouldComponentUpdate(nextProps, nextState, nextContext) {   
        console.log('nextprops',nextProps,'nextState',nextState);
            return nextProps.score !== this.props.score;
        }
        
        ```
        - shouldComponentUpdate 메서드가 호출된다. 그리고 이 메서드가 true를 리턴하며 렌더링이 일어나고 false를 리턴하면 렌더링이 일어나지 않는다.
    
    1. es6 - destructing assignment 문법
        ```javascript
        const {players, title} = props;
        return (
            <header>
              <Stats players={players} />
              <h1>{ title }</h1>
              <Stopwatch />
            </header>
          )
         
        ```
    1. Ref and Dom
        ```javascript
        class AddPlayerForm extends Component {
          textInput = React.createRef();
          
          handleSubmit = (e) => {
            e.preventDefault();
            this.props.addPlayer(this.textInput.current.value);
            e.currentTarget.reset();
          };
          
          render() {
            return (
              <form onSubmit={this.handleSubmit}>
                <input type="text" ref={this.textInput} placeholder="enter a player's name" />
                <input type="submit" value="Add Player" />
              </form>
            )
          }
        }
        ```
        - AddPlayerForm 컴포넌트에서 input 에 입력된 값을 계속 감시하였다.
        물론 validation을 체크하는 목적이라면 controlled 컴포넌트로 유지해야 하지만
        그런 경우가 아니라면 값이 입력될때 마다 렌더링이 일어나므로 그럴 경우에는 uncontrolled 컴포넌트로 만드는 편이 낫다.
        리액트에서는 createRef() 함수와 ref를 사용하여 Dom 노드에 접근할 수 있다. 아래의 예제에서 this.textInput.current 가 input Dom 노드이며 value 속성값에 접근하는 것은 DOM api 이다.
        그리고 currentTarget의 reset()도 DOM api 이다.

    1. PropTypes
    ```javascript
    import PropTypes from 'prop-types';
    Header.propTypes = {
      title: PropTypes.string,
      players: PropTypes.arrayOf(PropTypes.shape({
        id: PropTypes.number,
        score: PropTypes.number,
        name: PropTypes.string,
      })),
    };
    ```
    - type에 대한 오류는 runtime오류이기 때문에 미리 타입 체크하는 기능

1. redux 튜토리얼
    + redux는 프레임웍이다.
      
    + Publisher – Subscriber 구조로 action을 dispatch 하는것은 publish에 해당하고 publish 전에 변경된 상태를 읽을 필요가 있으면 먼저 subscribe 해야 한다.
      
    + store 는 single source를 갖고 있다.
      
    + store가 처음 생성되면 reducer를 실행해서 state를 초기화 한다.
      
    + action type 은 스트링이다.
      
    + action은 객체이다.
      
    + action creator 는 액션을 생성하는 함수이다.
      
    + reducer는 순수한 펑션으로 이루어져 있다.
      
    + action을 dispatch 하면 store에 reducer가 실행되고 reducer는 state, action을 입력으로 받아서 새로운 state를 생성한다.
      
    + store의 state를 바꾸는 방법은 action을 dispatch하는 방법밖에 없다.
    
    + store 메서드 중 변경된 상태를 받기위한 메서드는 subscribe() 
    ![](http://eastflag.co.kr/wp-content/uploads/2019/02/redux1.png)
    
1. react-redux 튜토리얼
    1. react-redux는 react에서 redux를 좀 더 편하게 사용하기 위한 라이브러리 
    1. import 규칙
        1) 동일한 자바스크립트 파일을 찾는다.
        2) 해당 폴더의 index 파일을 찾는다.
    
    ```javascript
    // store가 갖고있는 state를 현재 컴포넌트의 props로 subscribe한다.
    const mapStateProps = (state) => ({
      // 왼쪽에는 props, 오른쪽은 state
      products: state.products,
      users: state.users,
    });
    
    // action을 dispatch하는 function을 props로 매핑
    const mapActionProps = (dispatch) => ({
      updateUser: (name) => dispatch(updateUser(name)),
    });
    
    // 커링 함수(Curring function) , HoC(Higher-order Components) 개념을 알아야함
    export default connect(mapStateProps, mapActionProps)(App);
    ```
    
    1. 커링 함수(Curring function)
    ```javascript
    // 커링 function: parameter를 순차적으로 입력하는 방식
    const res2 = a => b => a + b;
    console.log(res2(1)(2));
    ```
    1. HoC(Higher-order Components)
        - 기본적으로 3rd party 라이브러리를 사용할때 해당 컴포넌트를 감싸서 기능 추가해서 새로운 컴포넌트로 쓰는 방식
        - 보통 커링 함수를 이용해서 만듬