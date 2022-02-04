목록

1. [html과 css가 만나는 법](#N1) 
2. [선택자와 선언](#N2)
3. [선택자의 종류](#N3)
4. [부모 자식 선택자](#N4)
5. [가상 클래스 선택자](#N5)
6. [다양한 선택자들](#N6) 
7. [타이포그래피](#N7)
8. [캐스케이딩](#N8)
9. [Box model](#N9)
10. [포지션](#N10)
11. [flex](#N11)
12. [Multi column](#N12)
13. [media query](#N13)
14. [float](#N14)
15. [배경](#N15)
16. [filter](#N16)
17. [blend](#N17)
18. [transform](#N18)
19. [transition](#N19)
20. [link & import](#N20)
21. [코드 경량화(minify)](#N21)
22. [preprocesser](#N22)
23. [Fontello](#N23)



***


## html과 css가 만나는 법 <a id= "N1"></a>
1. 태그 안에 style="color:red" 를 직접 넣어 사용

2. head 태그 안에 style태그 만들어서 사용 -> h2{color:blue}


## 선택자와 선언 <a id= "N2"></a>
ex.

`<style>`

  `h1{color:red;`

  `text-decoration:underline;}`

`</style>`

selector = h1

decoration = color: red; text-decoration: underline;


## 선택자의 종류 <a id= "N3"></a>

**tag 선택자** : 태그 안에 사용(id="" , class="")

**id 선택자** : css 사용 시 속성 앞에 # 붙여줌 (한 가지 속성에 유일하게 사용할 때)

**class 선택자** : css 사용 시 속성 앞에 . 붙여줌 (여러 개의 속성 스타일을 넣어줄 때)


## 부모 자식 선택자 <a id= "N4"></a>
ex.

`<style>`

   `ul li{color: red;}`

   `#lecture>li{border: 1px solid royalblue;}`  ( > 사용 시 직계 li만 해당)

   `ul, ol{background-color: powderblue;}`   (ul, ol 모두 같은 style 주고 싶을 때)

`</style>`

## 가상 클래스 선택자 <a id= "N5"></a>

* **pseudo class selector** : 클래스 선택자는 아님 특수한 선택을 하게 해주는 선택자

   ex. `<a>` 에 style 사용 시

   :active = {마우스를 누르고 있을 때의 변화}

   :hover = {마우스를 올려놨을 때의 변화 }

   :visited = {방문한 곳에 대한 변화}

   :link = {방문하지 않은 곳에 대한 변화}

   :focus = {tab 키를 눌렀을 시 포커싱됨 엔터 누르면 링크 클릭됨} 색상변경도 가능



## 다양한 선택자들 <a id= "N6"></a>

* **Universal Selector** : 모든 태그를 가리키는 선택자  (* 사용)

   ex. 

   a *, h1 *



* **Adjacent Silbling Selector** : 특정 태그 옆에 있는 태그 가리키는 선택자 (+ 사용)

   ex. 

   h1 + input => h1 옆에 있는 input태그를 가리킴



* **General Sibling Selector** : 특정 태그에 인접한 모든 태그를 가리키는 선택자 (~ 사용)

   ex. 

   h1 ~ input => h1에 인접한 모든 input태그를 가리 킴



* **Child Selector** : **직계 자식**만 가리키는 선택자 (> 사용)

   ex. [부모 자식 선택자](#N4)



* **First Child Pseudo-selector** : 자식 중 **첫번째**만 가리키는 선택자 (first-child 사용)

   ex. ul:first-li


 
* **Only Child pseudo-selector** : **단독**인 자식을 가리키는 선택자 (:only-child 사용)

   ex. 

   *:only-child => 모든 element 의 자식을 가리킴

   형제가 있을 경우 해당 안 됨



* **Last Chils Pseudo-selector** : 가장 뒤에 있는 태그를 가리키는 선택자 (:last-child 사용)

   ex. 

   .table>*:last-child => class 선택자로 지정한 table의 모든 직계에서 가장 마지막 element



* **Nth Child Pseudo-selector** : n번째 해당하는 자식을 가리키는 선택자 (:nth-child(A) 사용)

   ex. 

   table:nth-child(3) => table의 3번째 자식을 가리킴



* **First of Type Selector** : 처음 등장하는 태그를 가리키는 선택자 (:first-of-type 사용)

   ex. 
   
   span:first-of-type => 가장 앞에 있는 span태그를 가리킴



* **Nth of Type Selector** : n번째에 해당하는 태그를 가리키는 선택자 (:nth-of-type(A) 사용)

   ex. div:nth-of-type(2)  => div 중에서 2번째로 등장하는 태그를 가리킴

   ex. div:nth-of-type(odd) => 홀수에 해당하는 태그를 가리킴

   ex. div:nth-of-type(even) => 짝수에 해당하는 태그를 가리킴



* **Empty Selector** : 비어있는 태그를 가리키는 선택자 (:empty 사용)

   ex. div:empty => 비어 있는 div 태그를 가리킴


* **Negation Pseudo-class: (:not(X) 사용)

   ex. :not(#fancy) => id값을 fancy로 갖지 않은 모든 태그를 가리킴
 
   ex. div:not(:first-child) => 모든 div 태그 중에서 첫번째 자식이 아닌 것들 가리킴


## 타이포그래피 <a id= "N7"></a>

* **font-size** : 글씨 사이즈를 지정해주는 속성 (px, em, rem (단위))

   em, rem = 브라우저 설정에 따라 사이즈 달라짐


* **color** : 글씨 색깔을 지정해주는 속성

   rgb, 16진수 사용 => rgb(255,0,0) #FF0000


* **text-align** : 글씨 위치를 지정해주는 속성

   center, right, left, justify(왼쪽, 오른쪽이 공평하게 화면 차지함)


* **font-family** : 글꼴 지정해주는 속성
 
   ex.

   font-family: Arial, Verdana, "Helvetica Neue"; => 3개의 글꼴 우선순위 지정.

   serif, sans serif => 장식이 있고 없는 폰트를 의미하는 속성 (sans는 부정을 의미함)


* **font-weight** : 글씨의 두께를 지정해주는 속성

* **font** : font 속성의 모든 걸 한 번에 쓸 수 있는 속성 (* 작성 순서를 지켜야 됨)


* **web font** : 서버에서 폰트 다운로드해서 사용할 수 있는 방법

   중요한 것 : 폰트의 용량 (한국어의 경우)


## 캐스케이딩 <a id= "N8"></a>

* **우선 순위** : 웹브라우저 < 사용자 < 저자

  * 코드에서의 우선순위

    style attribute

    id selector

    class selector

    tag selector

   - 속성값에 !important 를 입력하면 가장 높은 우선순위로 변경됨 (좋은 방법x)



## Box model <a id= "N9"></a>

* **border** : border에 대한 속성값을 한 번에 줄 수 있음

   ex. border: 20px solid red;

* **padding** : box의 안쪽 여백

* **margin** : box의 바깥 여백

   margin 겹침 현상 = 두 개의 태그에 마진 값을 주면 더 큰 마진값이 태그 사이의 간격이 됨

* **width, height** : 너비, 높이 (inline 에는 적용 안 됨!!)  

* **box-sizing** : box 의 경계의 크기를 동일 시 함.  (box-sizing:border-box;)



## 포지션 <a id= "N10"></a>

**- element의 위치를 지정하는 방식**

* **relative** : 부모 element의 상대적 위치에 있음 (위치 이동하고 싶을 때, ofset쓰려면 사용해야 함.)


* **static** : ofset무시. 정적인 위치에 있음 (원래 있어야 하는 위치)

* **absolute** : html element의 위치를 기준으로 자리 잡아줌

   지정할 시 부모의 소속이 아님. html의 소속으로 변경됨

   부모가 position 값을 주면 그 부모의 위치에 맞춰서 offset값이 지정됨

   너비, 높이 직접 지정해줘야 함

* **fixed** : 지정한 위치에 고정 시킴 (스크롤 내려도 계속 그 위치에 보임. 스크롤로부터 독립)

   부모 없어서 너비, 높이 지정해줘야 함

* **ofset** : 지정한 만큼 이동

   ex. left:100px => 왼쪽으로 100px 만큼 떨어진 곳으로 이동함 (position을 줘야 함!)



## flex <a id= "N11"></a>

**- 레이아웃을 잡을 때 쓰는 기능**

* **display** : 적용한 태그의 크기 지정

* **flex-direction** : 적용한 태그의 위치를 지정

   default = row , row-reverse(반대로), column, column-reverse(반대로)

* **flex-basis** : flex의 방향에 해당하는 태그의 크기 지정

* **flex-grow** : 해당된 영역을 n등분 해서 채움

   ex. flex-grow: 1;

* **flex-shrink** : 화면 줄였을 때 크기 줄어들지 않음

* **align-items** : 화면에서 시작 하는 위치 값

   default = stretch, flex-start, flex-end, baseline

* **justify-content** : 선택한 content 위치를 지정함(화면 전체 상에서)

   center, flex-start, flex-end, space-between, space-around

* **align-content** : align-items와 비슷함. 한 행을 그룹으로 묶어서 그룹과 그룹 사이의 정렬 결정함



## Multi column <a id= "N12"></a>   

**- 화면이 큰 매체에서 사용하는 전통적인 레이아웃 기법**

* **column-count** : 컬럼의 수 지정

* **column-gap** : 컬럼 끼리의 간격 값 (여백)

* **column-width** : 컬럼의 폭

* **column-rule-style** : 컬럼 사이 절취선 (solid, dashed 등)

* **column-rule-color**

* **column-rule-width**

* **column-span** : 컬럼들을 뛰어넘어서 자유롭게 자기 위치 찾아감 (:all 사용)


## media query <a id= "N13"></a> 
  
 -사용법 : @media 

## float <a id= "N14"></a>   

**- 위치 변경 (ex. img와 글 같이 넣을 때 그림 위치 지정)**

 
## 배경 <a id= "N15"></a>

* **background-color** : 배경 색

* **background-image** : 배경 사진

* **background-repeat** : 배경 사진 반복 결정 

* **background-attachment** : 배경 사진 스크롤 결정

   fixed, scroll

* **background-size** : 배경 사진 크기 설정 (너비, 높이)

   cover, contain (화면 전체를 사용, 사진의 모든 부분이 나오게 함(여백 생김))

* **background** : 배경 색, 사진, 반복, 스크롤 등 한 번에 설정 가능


## filter <a id= "N16"></a>

   사용 방법

   -webkit-filter : blur(5px) or grayscale

   -o-filter(3px)

   filter(3px)

* **grayscale** : 흑백 효과 주는 정도 0에서 100%까지

* **blur** : 블러 효과 (단위 :px) (텍스트에도 가능)


## blend <a id= "N17"></a>

* **background-blend-mode** : 배경 사진과 색상을 혼합할 때 사용

* **mix-blend-mode** : 배경 사진과 적용된 element의 시각적 효과 



## transform <a id= "N18"></a>

- 해당 태그 모양 변경 (회전, 크기, 이동, 기울기 등)



## transition <a id= "N19"></a>

- 장면 전환

* **transition-property** : 장면 전환 효과를 줄 대상

   ex. all, transform 등  

* **transition-duration** : 효과 지속 기간(시간)


* **transition** : 위에 두 개 한 번에 적을 수 있음

* **transition-timing-function** : (ease, linear)

ease : 천천히 멈춤 ( 좀 더 자연스러움 )

linear : 갑자기 멈춤



## link & import <a id= "N20"></a>

`<link rel="stylesheet" href="style.css">`

  href 에 생성한 css파일 넣음


## 코드 경량화(minify) <a id= "N21"></a>

ctrl + alt + m

minify on save

## preprocesser <a id= "N22"></a>

  문법, 문법 변환기(컴파일)


## Fontello <a id= "N23"></a>

  특정 문자를 입력할 시 특정 이미지로 표현되게 함



