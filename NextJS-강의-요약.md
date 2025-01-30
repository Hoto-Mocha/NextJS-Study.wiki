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