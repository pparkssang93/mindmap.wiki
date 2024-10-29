# Mindmap wiki

<br/>
<br/>

## library

| 라이브러리  | 버전   |
|-------------|--------|
| typescript       | ^5.5.3 | 
| React       | ^18.3.1 | 
| json server       | ^1.0.0-beta.3 | 
| tailwindcss      | ^3.4.13 | 
| vite      | ^5.4.1 | 

<br/>
<br/>

## project branch

- main
- dev
- feat/~

**dev**

- main 브랜치로 합치기 전 모든 코드를 모으는 브랜치.
- 프로젝트 환경 설정 및 라이브러리 설치를 진행하는 브랜치.

**feat/~**

- 각종 기능 구현 브랜치.

<br/>
<br/>

## feat branch 

**feat/create-mindmap**

- ~~루트노드 컴포넌트 생성.~~ 
- ~~루트노드 여부에 따라 RootNode컴포넌트 h1 태그 텍스트 변경.~~
- ~~루트노드 h1 클릭시 주제 변경 event 설정.~~ 삭제 ❌.
- ~~json server useEffect 연결.~~
- ~~setTitle 상태 값에 따라 node 버튼 생성.~~ 삭제 ❌.
- 데이터 설정.
    - db.json에서 roots와 nodes endpoints를 나눠야 할까??
    - endpoints를 세분화하면 요청/응답이 간편할 것 같고, 한 곳에서 관리하면(nodes) style 적용이 쉬울 것 같다.
- ~~close btn 생성 -> toggle state false~~
- 레이아웃 설정.
- 글로벌 스타일.

<br/>

**feat/popup**

- popup menu.
    - ~~popup menu node input.~~
    - ~~노드 추가 버튼.~~
    - ~~RootNode 타이틀 변경 기능.~~
- popup click event.
    - ~~메뉴 on/off~~
- 공용 custom hook.

<br/>

**feat/node**

- ~~node contenxt 생성.~~
- node에서 사용할 데이터 구조 구상.
    - 자식 노드가 생성되면, 선택된 노드 옆에 UI가 표시될 수 있도록 데이터 설정 필요.
    - RootNode 컴포넌트는 정적인 컴포넌트라 정해진 데이터 제공이 가능하다. -> 하지만 그 자식 노드들은 ?? 
- HTTP method 설정
- node common UI 컴포넌트 

