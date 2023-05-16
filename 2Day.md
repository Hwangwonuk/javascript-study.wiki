### Number
숫자를 나타내는 자료형   
64bit로 **실수와 정수** 모두 표현 가능   
   
정상적이지 않는 숫자나 표현할 수 없는 범위의 수를 표시하는 NaN, Infinity   
- 1 / 0 == Infinity   
   
NaN을 반환하는 연산에는 다섯 가지 종류가 있습니다.   
```   

1. 숫자로 변환 실패 (예시: parseInt("blabla"), Number(undefined)와 같은 명시적인 것 또는 Math.abs(undefined)와 같은 암시적인 것)   
2. 결과가 허수인 수학 계산식 (예시: Math.sqrt(-1))   
3. 정의할 수 없는 계산식 (예시: 0 * Infinity, 1 ** Infinity, Infinity / Infinity, Infinity - Infinity)
4. 피연산자가 NaN이거나 NaN으로 강제 변환되는 메서드 또는 표현식 (예시: 7 ** NaN, 7 * "blabla") - 이것은 NaN이 전염성 있다는 것을 의미합니다.
5. 유효하지 않은 값이 숫자로 표시되는 기타 경우      
```
(예시: 잘못된 [날짜](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Date)    
```java
new Date("blabla").getTime(), "".charCodeAt(1))
```
   
- NaN과 NaN의 동작은 JavaScript에서 발명한 것이 아닙니다.   
부동 소수점 산술의 의미(NaN !== NaN 포함)는 [IEEE 754](https://en.wikipedia.org/wiki/Double_precision_floating-point_format)에 의해 지정됩니다.
   
### parseInt, parseFloat 명령어
문자열 "1" 과 1 은 다름   
명령어 뒤에 따라오는 괄호 안에 있는 문자열의 앞에서부터 Number를 인식함    
- "158.31입니다." 를 매개변수에 포함시켜도 158.31 'Number'를 추출해냄   
- "문자열 더하기 158.31 입니다." 를 매개변수에 포함시키면 Nan 'Number'이 출력된다.(문자열이 앞에있으면 NaN)   
   
   

***
   
### String
`Lecture06.js`
```javascript
var a='문자열은 따옴표로 둘러싸면 됩니다.';
var b="큰따옴표로도 문자열을 표현할 수 있습니다.";

var c="큰따옴표 문자열에는 따옴표 '를 사용할 수 있습니다.";
var d='따옴표 문자열에는 큰따옴표 "를 사용할 수 있습니다.';

var e="따옴표를 쓰고 싶다면 \'이렇게\' 사용하면 됩니다. 마찬가지로 \"큰따옴표\"도 쓸 수 있습니다.";
var f='따옴표를 쓰고 싶다면 \'이렇게\' 사용하면 됩니다. 마찬가지로 \"큰따옴표\"도 쓸 수 있습니다.';

var g="\\ 문자를 쓰고 싶다면 역슬래시를 두번 씁니다.";

var h="문자열에서 줄바꿈을 하고 싶다면, \n 역슬래시n을 사용합니다.";

var i=a+b;

var j="abcde";
```
### String 표현   
따옴표나( ' ), 큰따옴표( " )로 감싸서 문자열 표현   
문자열 안에 따옴표, 큰따옴표 등의 문자를 활용하려면 **escape character**를 활용   
escape character는 **역슬래시(/\)** 로 사용   
```
1. 줄바꿈 : \n
2. 따옴표 : \'
3. 큰따옴표 : \"
4. 역슬래시 : \\
```
   
   
***
   
### Object
number, string, boolean의 단순 자료형보다 _**더 복잡한 자료를 표현할 때 사용**_   
   
### 객체를 만드는 법
**중괄호 {}** 를 사용해 정의 가능   
   
객체는 속성의 집합으로 이뤄짐   
각 속성은 이름과 값으로 이뤄짐   
객체 정의 시 속성이름 : 값의 형태로 속성 정의 가능   
_**속성의 값은 모든 자료형이 가능, object 포함**_   

```javascript
var man = { name:"홍길동", age:20, height:180 }; // 객체의 속성을 정의
```
   
### 객체의 속성에 접근하는 법
객체 이름 뒤에 **점( . )** 을 사용하고 **속성 이름에 접근** 할 수 있음
```javascript
man.name // "홍길동"
```   
객체 이름 뒤에 **대괄호( [] )** 안에 **속성 이름을 문자열로 접근**할 수 있음   
```javascript
man["name"] // "홍긷동"
```
   
### 객체의 속성의 값을 변경하는 법   
객체 속성에 접근해서 변수에 값을 저장하듯이 사용   
```javascript
man.name = "이몽룡";
man.["age"] = 15;
```
   
