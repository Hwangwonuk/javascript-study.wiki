### Javascript의 특징
HTML+CSS와 함께 사용해 client side 웹 프로그램을 작성할 수 있다.   
웹 브라우저에서 바로 실행이 가능하다.   
   
### alert 명령어   
alert 뒤에 따라오는 괄호 안에 들어있는 메시지를 브라우저 경고창에 띄워주는 명령어   
   
### lecture01.js
`alert("hello world");`   
해당 코드를 로드하는 HTML 파일을 작성한다   
   
### index.html
```html
<html>
    <head>
    ...
    <script src="lecture01.js"></script>
    ...
    </head>
    <body>
    ...
    </body>
</html>
```

브라우저에서 작성한 HTML 파일을 불러들여 결과를 확인한다.   
   

***
   
   
### 개발자 도구 (Developer Console)
- 브라우저의 우측 상단 메뉴에서 더보기, 개발자 도구 메뉴를 이용해 활성화   
- 여러 탭 중 console 탭을 사용해 console 을 확인 가능   
- 직접 명령어를 입력해 실행 가능하며 (>) , 그 결과를 바로 확인 가능 (<)   
   
### console.log 명령어
- console.log 뒤에 따라오는 괄호 안에 들어있는 메시지를 콘솔창에 출력하는 명령어   
   
   
   

***
   
   
   
### 변수   
프로그램 실행 도중 임의의 값을 저장해 두고 읽을 수 있는 공간   
   
### 변수의 선언과 초기화
**선언** : 컴퓨터에게 변수를 사용할 것이라고 선언(알려주는) 역할   
   
**초기화** : 선언한 변수에 처음으로 값을 저장하는 과정    
   
**변수에 값을 저장하는 법** : 대입연산자 (=) 를 활용 콤마(,)를 활용해 여러 변수를 동시에 선언, 초기화 가능   
   
```javascript
var variable_name;
variable_name = value;
```
### prompt() 명령어   
보통 prompt() 함수는 두 개의 매개변수를 받습니다.   
첫 번째 매개변수는 사용자에게 보여줄 메시지입니다. 이 메시지는 대화 상자의 제목 또는 안내문으로 사용됩니다.   
   
두 번째 매개변수는 입력 필드에 미리 입력되어 있는 초기값입니다.   
사용자가 입력을 마치면, prompt() 함수는 사용자가 입력한 문자열을 반환합니다. 사용자가 "취소" 버튼을 클릭하면 null이 반환됩니다.   
예를 들어, 아래의 코드는 사용자에게 이름을 입력받고, 그 이름을 name 변수에 저장합니다.   
   
```javascript
let name = prompt("이름을 입력하세요", "");
alert(`안녕하세요, ${name}님!`);

let name = prompt("이름을 입력하세요");
console.log(name + "님 안녕하세요.");
```
이 코드를 실행하면, 대화 상자가 표시되어 사용자에게 "이름을 입력하세요"라는 메시지와 함께 입력 필드가 나타납니다.    
사용자가 이름을 입력하면, 입력한 이름이 name 변수에 저장되고,    
"안녕하세요, (사용자가 입력한 이름)님!"이라는 메시지가 나타납니다.   
   
   
   
***   
   
   
### 변수의 값 활용
변수의 이름을 사용하면, 변수의 값을 읽어서 사용 가능   
```javascript
var var1 = "1", var2 = "2", var3 = "3";

console.log(var1);
alert(var2);
prompt(var3);
```

### console.log 명령어
괄호 안에 여러 개의 메시지를 콤마(,)로 구분하여 활용할 수도 있음   
   
```javascript
console.log("홍길동", "님 안녕하세요")
```   
   
   
   
***
   
   
### 기본자료형
- **자료형이란?**   
변수에 저장할 수 있는 값의 종류를 자료형이라고 한다.   
   
### 자료형의 종류
   
**number Type** : 숫자
```javascript
var a = 100, b = 3.14;
```
**string Type** : 문자열
```javascript
var c = "안녕하세요", d = "a";
```
**boolean Type** : 맞다/틀리다를 표현
```javascript
var e = true, f = false;
```
   
### typeof() 명령어
typeof 뒤에 따라오는 괄호 안에 들어있는 변수의 type을 알려주는 명령어   
```javascript
var a = 100;
console.log(a, typeof(a));
//100 "number"라고 출력

var c = "안녕하세요";
console.log(c, typeof(c));
//안녕하세요 "string"라고 출력

var e = true;
console.log(e, typeof(e));
//true "boolean"라고 출력
```
