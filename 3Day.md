### undefined
시스템에서 어떤 **변수나 속성이 정의되지 않은 경우를 표현**하기 위해 사용   
선언만 하고 초기화가 되지 않는 변수의 타입이나 값   
객체의 정의되지 않은 속성의 타입이나 값   
   
### null
**개발자가 명시적으로 아무것도 없는 비어있는 상태를 나타낼 때 사용**   
typeof의 결과는 object이며 값은 null   
   
   

***
   
   
```javascript
// undefined
var uninitialized_var;
typeof(uninitialized_var); // undefined

var obj = { x:1, y:2 }

obj.x; // 1
obj.y; // 2
obj.z; // undefined

typeof(obj.z); // undefiend

// null
var null_var = null;
null_var; // null
typeof(null_var); // object(null 이라는 빈 객체)
```
   
   

***
   
   
## 산술연산자
### Arithematic operator
### 이항연산자 (binary operator)
두개의 피연산자(A, B)를 가지는 연산자. A 연산자 B 의 꼴로 사용함. 피연산자는 변수나 숫자가 될 수 있음.   

1. \+ 더하기
2. \- 빼기
3. \* 곱하기
4. / 나누기
5. % 나머지

### 단항연산자 (unary operator)
하나의 피연산자(A)를 가지는 연산자.   
보통 연산자A의 꼴로 사용함. 대표적으로 - 연산자가 있으며,    
-A의 꼴로 사용하는 경우 -는 이항 연산자가 아닌,    
단항연산자임. A변수에 -1을 곱한 효과가 발생.   
   
```javascript
var a = 5, b = 3;

a + b; // 8
a - b; // 2
a + 3; // 8
5 + 3; // 8
a * b; // 15
a / b; // 1.6666666666666667
a % b; // 5를 3으로 나눈 나머지. 2
-a; // -5

```
   

### 증감연산자 (++, --)
표현식 안에서 변수의 값을 증가하거나 감소시킬 수 있음.   
각각, A=A+1, A=A-1의 효과를 발생함.   
연산자를 변수 앞에 사용한 경우와 변수 뒤에 사용한 경우에 따라    
변수의 값을 업데이트 하는 순서가 바뀜.   
   
**Code 1**
```javascript
var a;

a = 1;
console.log(++a); // 2 -> a = a + 1과 같음
console.log(a); // 2

a = 1;
console.log(a++); // 1 -> a = a; 연산 후 + 1
console.log(a); // 2
Result 1

```
   
### Math 관련 명령어
1. Math.pow(A,b) : A의 B승을 구해 줌
2. Math.sqrt(A) : A의 제곱근을 구해 줌
3. Math.random() : 0~1 사이의 임의의 **난수**를 발생시켜 줌
```javascript
Math.pow(2, 3); // 8
Math.sqrt(16);  // 4
Math.random();  // 0.1158065041427152
```
   
   

***
   
   
## 함수 사용하기
### 함수의 정의
호출에 의해 여러번 실행할 수 있는 코드 블럭   
   
1. 반복되는 코드 감소   
2. 코드의 개발 및 수정 용이   
   
**함수 정의 구문**
```javascript
function 함수이름(파라미터1, 파라미터2){
    /*
        실행될 코드
    */
    return 반환값;
}
```
**파라미터** : 함수의 정의부분에 나열되어 있는 변수 여러개인 경우 콤마(,)로 구분.   
파라미터가 필요없는 경우 없어도 됨, 함수 안의 코드에서 변수처럼 활용 가능   
   
**return 구문** : 함수의 출력으로 내보낼 값 return 구문을 만나면 함수는 즉시 종료됨   
함수를 호출한 표현식은 반환값으로 대치됨   
   
### 함수의 호출 방법
함수이름(인자, ...) 의 형태로 호출   
   
**함수 호출 구문 예시**
```javascript
var inp = prompt();
console.log("Hello World"); 
var randomValue = Math.random();
```

