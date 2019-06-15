6/15일 1주차
수업 커리큘럼 - http://eastflag.co.kr
1.git, 컨버런스, ?? 등 써봐라 대부분의 회사가 사용한다
2. React element
2-1. react 코어 라이브러리를 호출할때,  페이징 방식으로 로딩시 마지막에 호출하지 않으면 오류 발생, 순서대로 실행해서 의존성 때문에 마지막에 호출
2-2. jetbrain의 webstorm 툴 사용
2-3. React.createElement(태그명, attr를 json으로 | null, 노드)
   - `type: keyof ReactHTML, props?: ClassAttributes<T> & P | null, ...children: ReactNode[]): DetailedReactHTMLElement<P, T>;`
2-4. 타입스크립트 -> "변수명: 타입" // 기존 -> "타입 변수명"
2.5. '...' 연산자 -> 나머지 연산자
2.6 createElement로 리턴하는 건, js 객체를 리턴 -> 실제 dom을 리턴하는게 아니라, dom에 매핑되는 js 객체를 리턴
2.7 리액트는 dom을 직접 다루는게 아니라, 매핑되는 js 객체를 다뤄서 메모리상 작업이 진행됨으로 속도가 빠르다.
