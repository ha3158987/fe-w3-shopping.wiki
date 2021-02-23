# Newly Learned...
>##### 목차


***

* ## Variable 만들기 
자주 쓰는 색상이나 반복되는 패턴이 있다면 변수에 담아 사용할 수 있다. 
```css
$변수명: 내용;
``` 
ex. <br>
![image](https://user-images.githubusercontent.com/65105537/108792810-7e208680-75c5-11eb-88fb-88348d078ce9.png)<br>

> Tip❗️<br>
> codepen에도 **SCSS로 작성한 코드를 바로 CSS로 변환해주는 기능**이 있다. (위: 클릭 전, 아래: 클릭 후)<br>
>![image](https://user-images.githubusercontent.com/65105537/108792955-cdff4d80-75c5-11eb-9c82-af9e77993c83.png)<br>
>![image](https://user-images.githubusercontent.com/65105537/108793095-1e76ab00-75c6-11eb-87da-c9fbf56e5c44.png)<br>
> 플러스 알파로 라쿤이 알려주신  https://www.sassmeister.com/ 라는 사이트도 있다는 걸 알아둘 것! 


***

* ## Nesting 하기
아래와 같은 구조의 html이 있다고 할 때, 
```html
  <ul class="navigation">
    <li><a href="#">About u</a></li>
    <li><a href="#">About u</a></li>
    <li><a href="#">About u</a></li>
  </ul>
```
 `<li>`태그를 선택하려면 CSS에서는 보통 아래와 같이 써왔다. 
```css
.navigation {
  list-style: none;
}

.navigation li {
  display: inline-block;
  margin-left: 30px;
}
```
SCSS에서는 같은 요소를 Nesting(괄호둥지 안에 또 둥지를 트는 것처럼)해서 이렇게 선택할 수 있다. 
```scss
.navigation {
  list-style: none;
  
  li {
    display: inline-block;
    margin-left: 30px;
  }
}

```

#### PLUS: `&`활용하기❗️
nesting을 더 깊이 활용하는 방법도 있는데, <br>
예를 들어 `.navigation li:first-child` 로 선택하는 대신, nesting으로 아래와 같이 선택할 수 있다.
```scss
.navigation {
  list-style: none;
  
  li {
    display: inline-block;
    margin-left: 30px;
    
    &:first-child { //가상 선택자 쉽게 만들기: &은 괄호 안에서 지금까지 사용된 셀렉터를 의미한다.
      margin: 0;
    }
  }
}
```
`&`은 nesting 안에서 `&`가 쓰여지는 시점까지 사용된 셀렉터를 의미한다. <br>
즉, 위 예시에서는 `.navigation li`를 대체하게 된다. 