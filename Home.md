# NoteApp
2016003681 오현주

## 설치방법  
`npm install  `  
`npm run build   `  
`node server  `  

## 우여곡절
폴리머로 시작하였지만 데이터베이스연동에서 막히고.. 리액트로 돌려서 결국... (파멸)

## Home
![home](https://github.com/hjoo5/2017OSD/blob/master/example-images/1.PNG)
* 색상변경
* 상단바 옆 시계
* draft.js를 사용한 에디터 구현
* 텍스트 꾸미기 가능 (Bold,Italic,Underline,Monospace)
* mongoDB와 연동시켜 save 버튼 클릭하여 저장 가능
* 상단바를 통해 다른 메뉴로 이동 가능

## Search
![search](https://github.com/hjoo5/2017OSD/blob/master/example-images/2.PNG)
* 검색기능 구현
* 검색 시 오래된 순서로 나온다.

## View
![view](https://github.com/hjoo5/2017OSD/blob/master/example-images/3.PNG)
* 지금까지 작성한 모든 노트 파일 볼 수 있다.
* 노트 파일은 오래된 순서로 나온다.
* 작성되어 있는 노트 파일을 delete 버튼을 눌러서 삭제할 수 있다.
* Update 버튼으로 수정이 가능하게하려했지만 실패하였다.

## Setting
* 로그인을 구현하기 위해 passport모듈을 이용해서 하려고 노력하였지만...회원가입을 할 때 생성하는 데이터필드를 못했습니다...

## Calender
![calender](https://github.com/hjoo5/2017OSD/blob/master/example-images/4.PNG)
* 달력구현
* 오늘의 날짜로 선택되어져 나온다.
* 달력을 넘기다가 오늘의 날짜로 빠르게 돌아갈 수 있는 버튼이 구현되어있다.