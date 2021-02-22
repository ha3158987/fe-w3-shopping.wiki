# Newly Learned...
> ##### 목차 <br>
> 1. <a href="https://github.com/ha3158987/fe-w3-shopping/wiki/%5BTIL%5D-Day-1-%3A-SASS%2C-SCSS%2C-nodemon-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0/_edit#preprocessor%EC%A0%84%EC%B2%98%EB%A6%AC%EA%B8%B0">Preprocessor(전처리기)</a> <br>
> 2. <a href="https://github.com/ha3158987/fe-w3-shopping/wiki/%5BTIL%5D-Day-1-%3A-SASS%2C-SCSS%2C-nodemon-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0/_edit#npm-node-package-manager">npm (node package manager)</a> <br>
> 3. <a href="https://github.com/ha3158987/fe-w3-shopping/wiki/%5BTIL%5D-Day-1-%3A-SASS%2C-SCSS%2C-nodemon-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0/_edit#sass-vs-scss">SASS vs. SCSS</a> <br>
> 4. <a href="https://github.com/ha3158987/fe-w3-shopping/wiki/%5BTIL%5D-Day-1-%3A-SASS%2C-SCSS%2C-nodemon-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0/_edit#sass-%EC%BB%B4%ED%8C%8C%EC%9D%BC%EB%9F%AC-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0">SASS 설치하기</a> <br>
> 5. <a href="https://github.com/ha3158987/fe-w3-shopping/wiki/%5BTIL%5D-Day-1-%3A-SASS%2C-SCSS%2C-nodemon-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0/_edit#sass-%EC%8B%A4%ED%96%89%ED%95%98%EA%B8%B0">SASS 실행하기</a> <br>
> 6. <a href="https://github.com/ha3158987/fe-w3-shopping/wiki/%5BTIL%5D-Day-1-%3A-SASS%2C-SCSS%2C-nodemon-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0/_edit#nodemon-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0">Nodemon 설치하기</a> <br>
> 7. <a href="https://github.com/ha3158987/fe-w3-shopping/wiki/%5BTIL%5D-Day-1-%3A-SASS%2C-SCSS%2C-nodemon-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EA%B5%AC%EC%B6%95%ED%95%98%EA%B8%B0/_edit#normalizecss--resetcss-%EC%84%A4%EC%B9%98%ED%95%98%EA%B8%B0">normalize.css & reset.css 설치하기</a><br>

***

* ## Preprocessor(전처리기)
Preprocessor란, 입력 데이터를 처리하여 다른 프로그램에 대한 입력으로서 사용되는 출력물을 만들어내는 프로그램을 말한다.<br> 
SASS는 사용자로 하여금 CSS를 보다 쉽게 입력할 수 있게하고, 입력된 데이터를 다시 CSS로 바꾸어 클라이언트(브라우저)가 이해할 수 있는 형태의 데이터로 전달한다.

***

* ## npm (node package manager)
심플한 커멘드 라인 인터페이스로 로컬 컴퓨터에서 패키지들(오픈 소스 툴, 라이브러리, 프레임워크 등)을 설치하고 관리할 수 있게 도와준다. <br>

***

* ## SASS vs. SCSS 
똑같이 실행이 되지만 문법이 다르다. <br>
SCSS문법이 실제 CSS의 문법과 유사해 SASS보다 더 많이 선호된다. 
![스크린샷 2021-02-22 오후 2 26 05](https://user-images.githubusercontent.com/65105537/108666696-17469300-751b-11eb-8a4b-e63b19e1b3f8.png)

***

* ## SASS 컴파일러 설치하기
터미널에서 프로젝트 파일로 옮겨간 뒤 아래 명령어를 입력한다. 
```js
//package.json 파일 만들기
npm init 
//sass 설치하기
npm install node-sass --save-dev 
```
**package.json**파일에서 아래와 같이 `devDependencies: "node-sass"`가 보여진다면 정상적으로 설치가 된 것!<br>
❗️명령어 끝에 `--save-dev`를 붙여주면 package.json 파일에 `devDependencies`로 추가되고, <br>
❗️명령어 끝에 `--save`만 붙여주면 package.json 파일에 `depedencies`로 추가된다.<br>
![image](https://user-images.githubusercontent.com/65105537/108676387-7b715300-752b-11eb-81bb-9bf5927f8e48.png)<br>
반대로 `npm uninstall node-sass --save-dev`를 하면 패키지를 삭제할 수 있다.<br>
> package.json 파일이 해주는 역할은 이 프로젝트에 어떤 패키지들이 필요한지 명시해주는 것이다. <br>
package.json 파일만 있으면, `npm install`이라는 명령어로 package.json 파일에 명시된(프로젝트에 필요한) 패키지들을 전부 자동설치 할 수 있다. 

***

* ## SASS 실행하기
package.json 파일에 아래 코드를 추가해 SASS를 실행할 script를 지정해준다.
```json

  "scripts": {
    "compile:sass": "node-sass [인풋 scss 파일경로] [아웃풋 css 파일경로] -w"
  },
``` 
참고로 `-w`는 변경사항이 생길 때마다 가장 최신상태로 업데이트 해준다는 뜻이다. Watch의 약자.<br>
Ex(경로는 해당 파일들의 위치에 맞춰서 설정).<br>
![image](https://user-images.githubusercontent.com/65105537/108684195-ed4e9a00-7535-11eb-84bd-739be14e12ec.png)
<br>
Script와 경로 지정이 완료 되었다면 터미널에서 아래 명령어로 SCSS파일을 CSS파일로 컴파일 해준다. 
```js
npm run compile:sass
```
Ex(터미널 실행화면).<br>
![image](https://user-images.githubusercontent.com/65105537/108682047-2c2f2080-7533-11eb-8a91-cdd975a5da54.png) 
<br>
이제 CSS 파일에 우리가 작성한 SCSS 코드들이 컴파일되어 들어가있는 것을 확인할 수 있을 것이다! <br>
❗️이 때, 컴파일러가 실행되고 있는 상태라 터미널을 종료시키면 실행이 멈춰버린다. 따라서 터미널을 사용해야 한다면 `cmd + t`로 새 터미널 창을 열어서 사용할 것. 


***

* ## Nodemon 설치하기
파일에 변화가 생길때마다 자동으로 적용해주는 노드몬.매번 refresh를 해야하는 수고스러움을 덜어준다.  <br>
이것 역시 설치방법은 유사하다. 프로젝트 폴더로 옮겨가서 아래 명령어를 입력한다.
```js
npm i -D nodemon
```
`-D`는 `--save-dev`를 하는 것과 똑같은 효과로 보인다.<br>
입력 후 package.json 파일에서 확인해보니 아래와 같이 `devDependencies`에 노드몬이 추가된 것이 보여진다.<br>
![image](https://user-images.githubusercontent.com/65105537/108717699-ea1cd380-7560-11eb-84a0-f728264c7581.png)
<br>
중요한 점은, 이렇게 설치 이후에 `scripts`에도 실행 명령어를 추가해줘야 한다는 것이다. <br>
```json
  "scripts": {
    "start": "nodemon ./bin/www"
  },
```
그래야지만 `npm start`를 했을 때 정상적으로 실행이 된다.

***
* ## normalize.css & reset.css 설치하기
여태까지는 메인 css파일 상단에 초기화 코드들을 직접 타이핑 해왔지만 오늘만큼은 라이브러리를 써보기로 했다. <br>
normalize.css와 reset.css는 브라우저에서 제공하는 기본 스타일을 초기화하는 방법으로 가장 많이 쓰인다.<br>
<br>
설치라는 말이 부적절하게 느껴질 정도로 세팅하는 방법은 간단하다. <br>
<br>
Reset.css – https://meyerweb.com/eric/tools/css/reset/ <br>
Normalize.css – https://necolas.github.io/normalize.css/ <br>
<br>
각 라이브러리의 이름과 동일하게 css파일을 생성하고 상단의 링크에서 제공하는 코드를 복 + 붙한다. 그리고 저장✨<br>
<a href="http://designbase.co.kr/webcoding-10/" target="_blank">참고한 사용방법 가이드</a>  <br>
 <br>
<**파일 추가한 모습**> <br>
![image](https://user-images.githubusercontent.com/65105537/108747884-4ee82600-7581-11eb-89ea-65fa87e941ec.png) <br>
<br>
그리고 html파일 상단(head)에 아래와 같이 올바른 경로의`link`태그를 추가해 각 파일들을 연결해준다. 
```html
    <link rel='stylesheet' href='/stylesheets/normalize.css'/>
    <link rel='stylesheet' href='/stylesheets/reset.css'/>
```

