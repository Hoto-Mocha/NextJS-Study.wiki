# 1. 기본 세팅
1. 먼저 VS Code와 NodeJS 18버전 이상을 설치
2. 프로젝트 폴더를 만든 후 VS Code에서 폴더 열기
3. 터미널에 create-next-app@14 입력
4. 선택사항은 다 기본값으로 할 것. App router는 yes
5. VS Code에서 방금 만든 프로젝트 폴더를 다시 열기
6. page.js의 Home에서 div태그 하나만 리턴하도록 싹 지우기
7. globals.css와 page.moudle.css의 내용 싹 지우기
-> NextJS 프로젝트 백지 상태 생성 완료
# 2. 페이지 레이아웃
Home에서 원하는 대로 HTML 태그와 css를 작성하여 메인 화면 꾸미기
- 태그 클래스를 지정하는 경우 className=""으로 할 것
- 변수를 사용할 때에는 {} 중괄호에 넣으면 됨
# 3. 다른 페이지 만들기
URL로 페이지를 나누는 행위를 Routing이라고 함. localhost:3000/main 이런 것
1. app폴더 안에 폴더 생성
2. 그 안에 page.js 생성
3. page.js에 html을 사용하여 꾸미기

이 때 app 하위에 생성한 폴더의 이름이 url이 된다. 폴더 이름이 main이면 그 안에 있는 page.js는 localhost:3000/main 접속 시 보여지는 것

만약 /abc/def라는 url에 페이지를 생성하고 싶으면 app/abc/def 폴더 안에 page.js를 생성하고 그 페이지를 구성하면 된다.
# 4. 레이아웃 사용
모든 페이지에 보일 HTML(예: 상단 메뉴바 등)은 모든 페이지에 해당 코드를 복붙하는 게 아니라 layout.js에 작성하는 것이 좋다.

layout.js 작동 원리
1. page.js 옆에 layout.js가 있으면 그걸로 page.js를 감싸서 보여 준다.
2. 상위 폴더에 layout.js가 있으면 그걸로 page.js를 1번 더 감싸서 보여 준다.
3. 그 상위 폴더에 layout.js가 있으면 그걸로 page.js를 1번 더 감싸서 보여 준다.
4. 무한반복
# 5. HTML 반복 생성은 map
배열의 내용을 가지고 같은 작업을 여러 번 수행하는 경우에는 map 함수를 사용하면 좋다.
`배열변수명.map(() => {})`
이 때 map 안에 들어가는 함수에는 파라미터를 2개까지 넣을 수 있다.
- 첫 번째 파라미터: 반복문이 실행될 때마다 배열 변수 안에 있는 값으로 대입된다.
- 두 번째 파라미터: 반복문이 실행될 때마다 배열 변수의 인덱스 값으로 대입된다.

`let 배열변수명 = [2,3,4]`

`배열변수명.map((변수, 인덱스) => {})`

반복문이 실행될 때마다 `변수`는 2, 3, 4가 되고, `인덱스`는 0, 1, 2가 된다.

map 안의 함수에서 return을 사용하면 return한 값을 배열로 담아준다.

`결과 배열 = 배열변수명.map((변수, 인덱스) => {return 10})`

> 결과 배열: [10, 10, 10]

# 6. 이미지 삽입
1. 이미지 파일을 public 폴더 안에 넣는다.
2. img 태그를 작성한 후 src 속성에 "/파일명.확장자"를 넣으면 된다.
img 태그 대신 Image 컴포넌트를 활용하여 lazy loading, 사이즈 최적화, layout shift 방지 효과를 낼 수도 있다.

Image 컴포넌트를 활용하려면 public 폴더에 있는 파일을 import해서 src 속성에 넣어줘야 제대로 작동한다. 경로만 넣으면 작동하지 않음.

예시:

`import 작명 from "/public/food0.png"`

`<Image src={작명}/>`

Image 컴포넌트는 장점도 있지만 사용에 복잡한 점이 많기 때문에, 적절하게 선택하는 것이 좋다.

# 7. 컴포넌트
길고 복잡한 html을 한 단어로 축약하기 위한 것. 같은 구조의 html을 반복해서 사용하기 유용하다.

컴포넌트 만드는 법
1. function 작명(){}
2. return (축약할 HTML)
3. <작명/> 사용

NextJS는 컴포넌트 종류가 2개이다.
> server component
> client component

아무데서나 대충 만든 컴포넌트는 server component

.js 파일 맨 위에 'use client'를 적고 컴포넌트를 작성하면 client component가 된다.

특징은 다음과 같다.
- server component에는 자바스크립트 기능을 넣을 수 없다.
- 반면 client component에는 자바스크립트 기능을 넣거나 useState, useEffect 등을 사용할 수 있다.
- 다만 server component는 로딩 속도가 매우 빠르다는 장점이 있다.
- server component는 검색엔진 노출에 이점이 있다.
- client component는 자바스크립트가 많이 필요하기 때문에 로딩 속도가 느리다.
- client component는 hydration 작업 때문에 로딩 속도가 느려진다.
> hydration 작업: html을 유저에게 보낸 후에 자바스크립트로 html을 다시 읽고 분석하는 일
- 따라서 큰 페이지는 server component, JS 기능 필요한 곳만 client component로 만드는 것이 NextJS를 사용하는 의미가 있는 것이다.

# 8. export
변수나 함수를 다른 파일에 빼 놓고 불러와서 사용하고 싶다면 export를 사용해서 먼저 import 가능하도록 만들어야 한다.

`let age = 20;`

`export default age;`

하지만 export default는 한 파일에 한 번밖에 사용할 수 없기 때문에, 만약 여러 개의 변수나 함수를 동시에 export하고 싶다면 `export {변수명 or 함수명}`을 사용하면 된다.

`export {age, name}`

다만 export할 때 중괄호를 사용했다면 import 할 때에도 중괄호를 붙여야 한다. 또 export한 변수명을 그대로 import해야 한다.

`import {age, name} from './data.js'`

# 9. props
컴포넌트 안에 컴포넌트가 있으면 상위 컴포넌트는 부모 컴포넌트, 하위 컴포넌트는 자식 컴포넌트라 부른다.

부모 컴포넌트의 변수를 자식 컴포넌트에서 사용하기 위해서는 props 문법을 사용해야 한다.

`<자식_컴포넌트 변수명="데이터"/>`
> `데이터`를 `자식_컴포넌트`에 `변수명`으로 전달한다.

자식은 function의 매개변수에 `props`를 작성하고 `props.변수명` 사용

`function CartItem(props) {props.변수명}`

자식 컴포넌트에서 부모 컴포넌트로 데이터를 전송하거나, 자식 컴포넌트 사이에 데이터를 전송할 수 없다. 이 때에는 최상위 컴포넌트에 데이터를 선언해 놓고 사용할 것

# 10. state
js에서는 변수의 값이 바뀌어도 해당 변수를 출력하던 HTML이 변수의 값이 바뀜에 따라 자동으로 업데이트 되지 않는다.

어떠한 값이 변화될 때 그 값을 출력하던 HTML이 자동으로 업데이트되게 만드려면 state를 사용해야 한다.

`let [변수, 변수변경] = useState(초기값)`

와 같이 state를 선언할 수 있으며, `변수`는 변수로서 사용 가능하고, 변수를 변경하고 싶을 때에는 `변수변경(변경할 값)`으로 변수를 바꿀 수 있다. `변수변경` 함수를 사용함과 동시에 `변수`가 출력되던 HTML이 다시 렌더링되는(다시 그려지는) 것.

다만 굳이 바뀔 일이 없는 값이나 바뀔 때마다 다시 렌더링될 필요가 없는 데이터의 경우 state를 사용할 필요는 없다.

# 11. array 복사
`let [수량, 수량변경] = useState([0, 0, 0])`

`let copy = [...수량]`

`copy[0]++`

`수량변경(copy)`

array 자료형은 `copy = 수량`과 같이 복사하게 되면 같은 저장소를 가리키는 주소만을 복사하게 된다. 따라서 copy의 값을 이리저리 바꾸어도 `copy == 수량`은 항상 참이며 완전히 독립적인 복사본을 만들기 위해서는 `[...수량]`을 사용해야 한다.

`...`을 spread operator라 하고, 뜻은 괄호를 제거하는 것으로 생각하면 된다.

`...[1,2,3]`을 작성하면 그 자리에 `1,2,3`이 남는 것.

따라서 `...수량`을 작성하면 그 자리에 수량의 값들만 남게 되고, 이것을 대괄호로 감싸 다시 새로운 배열로 만드는 것이다.

이렇게 나온 독립적인 사본을 shallow copy 또는 deep copy라고 한다.

object 자료형(중괄호)도 똑같은 방법으로 복사본을 생성할 수 있다. 다만 숫자나 boolean 등은 괄호가 없기 때문에 `...`연산자를 사용할 필요가 없다.