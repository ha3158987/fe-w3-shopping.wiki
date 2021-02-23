# Newly Learned...
>##### 목차
>1. <a href="">Variable 만들기</a>
>2. <a href="">Nesting 하기</a>
>3. <a href="">link & :hover </a>
>4. <a href="">darken() & lighten()</a>
>5. <a href="">Mixins</a>
>6. <a href=""></a>
>7. <a href="">float  사용 시 clearfix 가상요소 만들기</a>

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


***

* ## :link & :hover 
#### CSS
```css
.btn-main:link {
  background-color: #f08a5d;
}
.btn-main:hover {
  background-color: #ea5717;
}
```
#### SCSS 
```scss
$color-tertiary: #b83b5e; //pink

.btn-main {
  &:link {
    background-color: $color-secondary;
  }
  &:hover {
    background-color: darken($color-secondary, 15%);
  }
}
```

***

* ## darken() & lighten()
SCSS에는 색상을 어둡게, 또는 밝게 만들어주는 함수가 존재한다. <br>
사용법은 아래와 같다. <br>
첫 번째 인자는 색상코드, 두번째 인자는 얼마나 어둡게 또는 밝게 할 것인지를 퍼센트로 지정해서 전달해주어야 한다.<br> 
```scss
//ex.
$color-secondary: #f08a5d; //orange
$color-tertiary: #b83b5e; //pink

background-color: darken($color-secondary, 15%);
background-color: lighten($color-tertiary, 10%);
```

***

* ## Mixins

Mixin이란 재사용을 목적으로 묶어놓은 코드뭉치로, `@mixin`으로 정의하고, `@include`로 호출한다.<br>
이렇게 `@mixin`을 정의해주면, `@include`를 사용해서 하위 어디에서든 `clearfix`에 포함된 속성들을 적용할 수 있게된다. 
```scss
@mixin clearfix {
  &::after {
    content: "";
    clear: both;
    display: table;
  }
}

nav {
  @include clearfix;
}
```


***

* ## float  사용 시 clearfix 가상요소 만들기
이브가 알려준 float 사용 팁❗️<br>
**부유하는 요소**를 담고 있는 부모 요소에 after 가상 선택자를 사용해 clear 속성을 적용하면 부유하는 요소로 인해 다음에 나오는 요소가 가려지거나 다음 요소의 컨텐츠가 밀리는 현상을 막을 수 있다.<br>
```scss
//float을 쓰려면 clearfix라는 가상요소를 만들어 컨텐츠가 float할 수 있는 영역을 지정해준다.
.clearfix::after {
  content: "";
  clear: both;
  display: table;
}
```
<a href="https://codepen.io/letsBeCodeGenius/pen/KKNXWQR?editors=1100" target="_blank"><코드펜에서 보기></a>


