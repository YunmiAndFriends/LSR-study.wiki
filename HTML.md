목록

1. [HTML의 역사](#N1)
2. [하이퍼텍스트와 속성](#N2)
3. [태그의 중첩과 목록](#N3)
4. [변천사와 통계](#N4)
5. [자주 쓰이는 태그](#N5)
6. [표](#N6)
7. [form](#N7)
8. [정보로서의 HTML](#N8)
9. [의미론적인 태그](#N9)
10. [검색엔진 최적화](#N10)

***


## HTML의 역사 <a id= "N1"></a>
1.  GML(1960) 
2.  SGML(꺽쇠 사용 시작) 
3. SGMLguid(17개 태그있었음) 
4. HTML(a태그 추가한 것)

## 하이퍼텍스트와 속성 <a id= "N2"></a>


#### `<a>` : 링크를 거는 태그 (anchor)     

 속성 :

      href = "이동 하고 싶은 링크 작성" 

      target = 새로운 파일로 열고 싶을 때 "_blank" 사용

      title = "마우스 올려놨을 때 보이는 글 작성"

## 태그의 중첩과 목록 <a id= "N3"></a>
#### `<li>` : 목록을 표현하는 태그 (list)


#### `<ul>` : 순서가 없는 리스트 (unordered list)


#### `<ol>` : 순서가 있는 리스트 (ordered list) ex. 1. HTML 2. CSS

`<ul>`

 `<li> </li>`

`</ul>`

이렇게 중첩하여 사용 가능


## 변천사와 통계 <a id= "N4"></a>
  HTML의 연대기 : HTML 1 ~ HTML 5

  1부터 지금까지 살아 있는 태그들은 상당히 중요한 태그
  
  통계상 자주 쓰이는 태그 및 속성도 중요


## 자주 쓰이는 태그 `<>` <a id= "N5"></a>
#### `<p>`: 단락을 표현하는 태그 (paragraph)

#### `<br>` 줄바꿈을 할 때 사용하는 태그 (A forced line-break)

#### `<img>`: 웹사이트에 이미지를 포함시키는 태그 (image)

   태그를 닫을 필요가 없음

 속성: 

      src = "이미지 이름(확장자까지)"

      width, height = "사진의 크기(너비, 높이)"

      alt (alternative text) = "이미지가 깨져서 나오지 않을 시 나오는 대안 메시지"
 
      title = "이미지에 마우스 올라놓았을 때 나오는 메시지"


## 표 <a id= "N6"></a>

#### `<table>` `<th>` `<tr>` `<td>`: 표를 표현하는 태그(table header, table row, table data)

 속성:

      border = "테두리 굵기 숫자" (table에)

      rowspan = "세로 병합할 칸 숫자" (td에)

      colspan = "가로 병합할 칸 숫자" (td에)


## form <a id= "N7"></a>
#### `<form>`: 서버로 데이터를 전송할 때 사용하는 태그

 속성:
   
      action = "입력한 데이터를 서버로 보낼 때 도착할 url"

      method = "데이터를 전송할 방법"

      -method 속성 값  (지정하지 않을 시 get이 default)

        get = url을 이용하여 데이터 전송하는 방식

        post = 데이터 숨겨서 전송 (안전함)





#### `<input>`: 

 속성:

      type = 입력할 값의 타입 ("text", "password", "radio", "checkbox") 

      name = 이름 설정(서버로 전송할 이름) = 정보

      value = 미리 보여줄 default 값 또는 넘어갈 값(name을 통일 시킬 때는 value값으로 구분을 줘야 함)
  
      onclick = 클릭 시 발생할 이벤트

      placeholder = "default 값"

      autofocus = 사용자가 페이지에 접근했을 때 커서를 주고 싶은 input창에 입력

      required = 입력을 안 하고 제출할 시(서버로 보낼 시) 오류 메시지 띄워줌(유효성 관계 있음)

      pattern = 입력 제한 (정규 표현식)
      ex. [a-zA-Z] => 알파벳 한 글자
          [a-zA-Z][a-zA-Z] => 알파벳 두 글자
          [a-zA-Z].  => . 은 어떤 문자든 상관없다는 뜻
          [a-zA-Z].+  => -+ 는 어떠한 문자든 하나 이상 있어야 한다는 뜻
          [a-zA-Z].+[0-9] => 마지막이 숫자로 끝나야 한다는 뜻 

      autocomplete = 자동 완성 기능

      -autocomplete 속성 값 (자동 완성 기능 on/off)

        on = 자동 완성 켬 (form 태그 안에 있는 모든 input에 대해)
    
        off = 자동 완성 끔 (form 태그 안에 있는 모든 input에 대해)
 
        특정한 input에만 따로 설정하고 싶다면 그 input에 또 autocomplete하면 됨

 

      



##### input type 속성 값    

      text = 글씨 입력

      password = 암호화 *

      radio = 단일 선택 버튼

      checkbox = 다중 선택 버튼

      checked = radio, checkbox 사용 시 쓰는 속성 값으로, defatlt로 선택해 놓을 부분에 넣어줌

      submit = 전송 버튼 (클릭 시 전송 이벤트 발생하는 버튼)

      button = 버튼 (ui만 있는 버튼)

      hidden = ui가 필요없거나, 몰래 서버쪽으로 전달해야 하는 경우      

      number = 숫자만 입력 가능 (문자 안 써짐)

      data = 연도 월 일

      month = 연도 월

      week = 연도 n번째 주

      time = 연도 시간

      email = 이메일 입력( 이메일이 아닌 걸 입력하면 오류 메시지 띄워줌)

      search = 검색할 때 사용

      tel = 전화번호 입력

      url = url 입력 (ulr 아닐 시 오류 메시지 띄워줌)

      range = 슬라이더 생성됨 (min, max값 설정하면 그 숫자 담을 수 있음)



#### `<label>` : 이름표

 속성: 

      for = input의 id값과 같은 값 입력하여 이름을 줌


#### `<textarea>`: 여러 줄 입력창

 속성:

      rows = "2" 2줄 입력 가능

      cols = "50" 50글자 입력 가능

    - default 값 설정을 원할 시 : 태그의 안쪽에 입력

      ex. <textarea rows="2"> default </textarea>





#### `<select>`: 선택할 수 있도록 해주는 태그

 속성: 


       name: 서버로 전송할 이름 

       multiple: ctrl 이용하여 다중 선택 가능
 
#### `<option>`: 선택지 태그 (select 태그 안에 넣음)

 속성: 

       value: 서버로 전송될 때의 실제 데이터(컴퓨터가 받아들이기 편함)


## 정보로서의 HTML <a id= "N8"></a>
#### `<font>`: 글씨에 대해 꾸며줌. 글에 대한 정보일 뿐. 설명은 하고 있지 않음.

#### `<meta>`: 데이터를 설명하는 meta데이터

## 의미론적인 태그 <a id= "N9"></a>

#### `<header>` `<footer>` `<article>` `<section>`: semantic tag(의미론적인 태그)


## 검색엔진 최적화 <a id= "N10"></a>

seo : Search Engine Optimization