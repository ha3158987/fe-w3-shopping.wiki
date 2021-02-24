> ##### 목차
> 1. <a href="https://github.com/ha3158987/fe-w3-shopping/wiki/%5BTIL%5D-Day-3:-Grid-%EC%9D%B5%ED%9E%88%EA%B8%B0#grid-%EC%82%AC%EC%9A%A9%ED%95%98%EA%B8%B0">Grid 사용하기</a> 
> 2. <a href="https://github.com/ha3158987/fe-w3-shopping/wiki/%5BTIL%5D-Day-3:-Grid-%EC%9D%B5%ED%9E%88%EA%B8%B0#%ED%98%84%EC%9E%AC%EC%A7%84%ED%96%89%EC%83%81%ED%99%A9">현재진행상황</a>

***

### Grid 사용하기
오랫동안 to-learn list에 묵혀졌었던 grid를 오늘에서야 공부해보았다.
grid로 깔끔한 네모박스들을 만들어보자! 
```html
<div class="container">
  <div class="item">1</div>
  <div class="item">2</div>
  <div class="item">3</div>
  <div class="item">4</div>
  <div class="item">5</div>
  <div class="item">6</div>
  <div class="item">7</div>
</div>
```
```scss
.container {
  width: 500px;
  display: grid;
  grid-template-rows: repeat(2, 100px); //100px높이의 행을 2개 만든다.
  grid-template-columns: repeat(5, 1fr); //1fraction의 비율로 5개의 칸을 만든다.
  //넘치는 암시적 행의 높이가 똑같이 100px이 되게 해준다.
  grid-auto-rows: 100px;
}

.item:nth-child(1) {
  grid-column: 1 / 3; //1번 박스를 1번에서 3이 있는 위치까지 늘린다는 뜻.
}

.item:nth-child(2) {
  grid-column: 3 / 6; //2번 박스를 3번에서 6이 있는 위치까지 늘린다는 뜻.
}
```
위 예시를 실행하면 아래와 같은 그리드 박스가 생긴다.<br>
![image](https://user-images.githubusercontent.com/65105537/109036499-02315600-770d-11eb-83f1-4a13344e6c51.png)
![image](https://user-images.githubusercontent.com/65105537/109035310-dbbeeb00-770b-11eb-99fb-8a61804f07b1.png)
#### <a href="https://codepen.io/letsBeCodeGenius/pen/poNWeaK" target="_blank">codepen에서 보기</a><br>
찐도움이 되었던 블로그: https://heropy.blog/2019/08/17/css-grid/
(블로그의 영상으로 보면 이해가 훨씬 쉽다!)

***

### 현재진행상황 
![image](https://user-images.githubusercontent.com/65105537/109032293-d90ec680-7708-11eb-9ef6-2ac199ba6628.png)
현재시간 새벽 1시 8분 🕐<br>
지금에서야 필요한 기본 UI작업을 끝넀다.<br>
항상 재미있게 느껴왔던 UI였는데, 정석으로 해보자고 마음먹고 시작을 하니 안다고 생각했지만 제대로 알고 있지 못한 부분들이 너무나 많다는 걸 느꼈다.<br>
<br>
fetch도 공부해야하고 express도 더 공부해야하는데.. 갈 길이 구만리라 마음이 조급해진다. <br>
그러다보니 도저히 즐길래야 즐기기가 어렵지만 그래도 미뤄왔던 Grid를 사용해보면서 마음 한 구석에 뿌듯함이 생기기는 했다 사실.😬<br>

⭐️ 자, 이제 본격 환경세팅하러 가보자 ⭐️
 

