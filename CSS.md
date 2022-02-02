목록

1. [html과 css가 만나는 법](#N1) 
2. [선택자와 선언](#N2)
3. [선택자의 종류](#N3)
4. [부모 자식 선택자](#N4)
5. [가상 클래스 선택자](#N5)
6. [다양한 선택자들](#N6)
7. [](#N7)
8. [](#N8)
9. [](#N9)
10. [](#N10)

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

pseudo class selector : 클래스 선택자는 아님 특수한 선택을 하게 해주는 선택자

`<a>` 에 style 사용 시

:active = {마우스를 누르고 있을 때의 변화}

:hover = {마우스를 올려놨을 때의 변화 }

:visited = {방문한 곳에 대한 변화}

:link = {방문하지 않은 곳에 대한 변화}

:focus = {tab 키를 눌렀을 시 포커싱됨 엔터 누르면 링크 클릭됨} 색상변경도 가능



## 다양한 선택자들 <a id= "N6"></a>

**Universal Selector** : 모든 태그를 가리키는 선택자  (* 사용)

ex. a *, h1 *

**Adjacent Silbling Selector** : 특정 태그 옆에 있는 태그 가리키는 선택자 (+ 사용)

ex. h1 + input => h1 옆에 있는 input태그를 가리킴