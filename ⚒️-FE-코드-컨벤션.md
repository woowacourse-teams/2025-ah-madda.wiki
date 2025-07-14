아래 모든 규칙들은 "6개월 후의 나"와 "팀원들"을 위한 것이에요. 

당장은 번거로워도 장기적으로는 개발 속도를 훨씬 빠르게 만들어줍니다! 😎

## 변수

- [`var` 사용을 금지합니다.](https://velog.io/@keemsebin/var-let-const)
    - 호이스팅으로 인한 예측 불가능한 동작을 방지하기 위함이에요. var는 예측하기 어려운 버그를 만들어내기 때문에 금지합니다.
- 변수를 조합하여 문자열 생성시 “+“ 금지합니다. 대신 리터럴을 사용(백틱)합니다.
    - 문자열임을 강조하기 위함이에요. 코드가 훨씬 읽기 쉽고 실수할 확률이 줄어들어요.
- 상수는 영문 대문자 스네이크케이스 : `API_KEY`
    - 상수임을 명확히하고 가시성을 챙기기위함이에요.
- 변수명 의미를 확실히 나타낼 수 있도록 줄임말을 쓰지 않아요.
    - 코드가 문서가 되어야 해요. 6개월 이후에도 이해할 수 있는 변수명을 지어야 다시 돌아봤을 때 이해가 가능해요.
- 자료구조의 네임 자체가 변수명에 들어가지 않도록해요.
    - 과일에 대한 배열이 필요하다면, `fruitsArr`보다는 `fruits`라고 사용해요.
- 만약 변수에 할당되는 값이 boolean인 경우에는 is를 접두사로 붙여요.
    - 타입을 코드에서 명시해서 의미를 명확하게 나타내기 위함이에요.
- map 사용시 **변동되는 리스트라면** key값을 고유하게 잘 설정해주기
    - 리스트 순서 변경 시 버그를 유발할 가능성이 있기 때문에 사전에 방지 하기 위함이에요.

## 함수

- 화살표 함수를 사용합니다.
    - this 바인딩으로 생길 문제를 예방하고 코드 일관성을 위해 통일하기 위함이에요.
    - function 키워드를 쓰지 않아요.
        
        ```jsx
        const Arrow = () => {} // O
        function Arrow () {} // X
        ```
        
- 함수명은 어떤 일을 하는지 명확히 묘사합니다. 동사+명사의 조합으로 이루어져요.
    
    ```jsx
    // 나쁜 예 - 모호한 함수명
    const user = () => getCurrentUser();
    const validation = (email) => /\S+@\S+\.\S+/.test(email);
    const data = (id) => fetch(`/api/users/${id}`);
    
    // 좋은 예 - 명확한 동사+명사
    const getCurrentUser = () => getCurrentUser();
    const validateEmail = (email) => /\S+@\S+\.\S+/.test(email);
    const fetchUserData = (id) => fetch(`/api/users/${id}`);
    ```
    
    - 함수의 역할을 명확히 표현해야 코드 리뷰 시에도 이해도가 올라가요.
- 컴포넌트가 직접 처리하는 이벤트 핸들링 함수는 `handle` 로, 누군가에게 알려주거나 누군가로부터 받는 이벤트는 `on` 으로 시작해요.
    
    ```tsx
    const Form = () => {
      // 제출하기 버튼 클릭 로직...
      const handleSubmitClick = () => { /.../}
      
      return (
      <>
        <ChildrenForm onSubmitClick={handleSubmitClick}/>
      </>
      )
    }
    ```
    
- 중복함수는 utils 폴더에 모아서 재사용해요.

이런 함수 네이밍 규칙들은 **"코드가 문서가 되게"** 만들어줘요. 주석 없이도 함수명만 보고 역할을 알 수 있고, 팀 전체가 일관된 방식으로 코드를 작성할 수 있게 됩니다. 이런 컨벤션이 개발 속도와 코드 품질에 엄청난 차이를 만들어요!

## 컴포넌트

- 리액트 컴포넌트,도메인 요소만 `PascalCase` 사용하도록 해요.
    - PascalCase를 통해 리액트가 컴포넌트로 인식하도록 해요.
    - 여기서 말하는 도메인이란, 우리가 폴더구조상 정한 컨벤션이에요. ex) Cart, Product, Order
    - 그 외에는 `camelCase`를 사용해요. ex) type, d.ts파일, ts파일- 의미없는 div 또는 컴포넌트 최상단은 fragment 사용해요.
    - 불필요한 DOM 노드로 인한 CSS 레이아웃 깨짐을 방지해요.
    
    ```jsx
    const InfoText = () => {
    	
      return (
        <>
          <h1>Welcome!</h1>
          <p>This our new page, we're glad you're are here!</p>
        </>
      )
    }
    ```
    
- children이 불필요할 땐 selfClosing을 사용해요.
    - jsx 닫기 전 spacing을 추가해요.
        
        ```jsx
        <Button onClick={onClick} /> // O
        <Button onClick={onClick}/> // X
        ```
        

## 타입

- type으로 통일해요
    - interface로는 불가능한 유연한 타입 정의(union)이 불가하고, 더 복잡한 타입을 다루기 용이해요.
- 컴포넌트 인자에 대한 타입은 컴포넌트 상단에 선언해요.
- 그 외의 타입들은 types 폴더에 위치시켜요.(컴포넌트 인자에 배열이나 객체 등이 있다면 이 타입도 types 폴더로 정의합니다.)
- prop의 타입명은 `OOOProps` 로, api response 타입명은 `OOOResponseTypes` 으로 통일해요.

## Style

- 최대한 시맨틱 태그를 잘 활용하도록 해요.
    - 구조의 의미를 살리고 접근성을 높이기 위함이에요.
    - section, article, main, aside 등의 의미를 명확히 구분하기 위함이에요.
    - div는 시맨틱 의미가 없어, 구조만 잡을 때 사용하기 적합해요.
    - 따라서, div를 대체할 수 있는 시맨틱 태그의 위계 질서를 정의했어요.
        - Layout → Container → Wrapper → Style
        
        ```tsx
        <div css={applicantLayout}>
          <div css={applicantContainer}>
            <div css={applicantWrapper}>
        ```
        
- 스타일 관련 코드는 `컴포넌트.styled.ts`에 정의해요.
    - 관심사의 분리를 통해 유지보수를 용이하게 하기 위함이에요.
- @emotion/styled는 컴포넌트 스타일 정의에 사용해요.
    - JSX와 함께 사용되며, 구조 단위로 스타일링하기 좋기 때문이에요.
- @emotion/styled를 사용하는 컴포넌트는 `Styled` 접두사를 붙여요.
    
    ```jsx
    export const Button = () => {
    
      return (
        <StyledButton>{...}</StyledButton>
        )
    }
    
    const StyledButton = styled.button``;
    ```
    
- @emotion/react는 조건부 스타일이나 css 객체 스타일링 시 사용해요.
    - 스타일 조합, 조건부 렌더링, 임시 스타일 적용이 가능해서예요.
- svg 파일 사용시 네이밍은 `PascalCase` 로 해요.
    - 예시 : LeftArrow.svg
<p align="right"><i>Version 1.1</i></p>