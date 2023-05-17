## 관계연산자
### Relational operator, 관계연산자
두 표현식(A, B)의 관계를 비교하는 이항연산자. 관계에 따라 boolean 타입의 true, false로 표현됨.   
   
![image](https://github.com/Hwangwonuk/javascript-study/assets/86584999/c71aab9a-c628-4e5a-987a-48bc1b87fc04)

   
   
### Logical operator, 논리연산자
두 boolean 피연산자에 대해 연산하는 연산자.   
   
![image](https://github.com/Hwangwonuk/javascript-study/assets/86584999/a78d84c0-9bd5-4a29-b27f-0617a109e433)
   
### AND(&&) 연산자
두 피연산자가 모두 true인 경우에만 true를 나타내는 이항연산자   
![image](https://github.com/Hwangwonuk/javascript-study/assets/86584999/6524e35a-99b8-4960-9c85-90eff7a6e469)
   
### NOT(!) 연산자
피연산자가 true인 경우 false를, false인 경우 true를 나타내는 단항연산자   
   
```javascript
var a = 1, b = 2, c = 3, d = 4;
var e = "a", f = "b", g = "c", h = "d";

// number
a < b;   // true
a > b;   // false
a <= b;  // true
a >= b;  // false

a == a;  // true
a == b;  // false
a != b;  // true
a != a;  // false

// string
e == e;  // true
e != e;  // false
e < f;   // false -> 사전순 a to z 비교
f < e;   // false;
"a" < "b"// true 

// and
true && true   // true
true && false  // false
false && true  // false
false && false // false

// or
true || true  // true
true || false // true
false || true // true
false || false // false

// not
!true  // false
!false // true

```
   
   
***
   
   
### 연산자 우선순위
수학에서 곱하기를 더하기보다 먼저 계산하는 것 처럼, Javascript에서도 연산자에 우선순위가 존재.   
   
**우선순위 순으로 정리한 연산자**
1. ++, --
2. !                // Logical Operator
3. *, /, %          // Arithmetic Opertor
4. +, -             // Arithmetic Opertor
5. <, <=, >, >=     // Relational Operator
6. ==, !=           // Relational Operator
7. &&               // Logical Operator
8. ||               // Logical Operator
   

### 괄호
우선순위를 명시하기 위해 괄호를 사용. 괄호안의 계산식이 먼저 계산됨.
   
**부가적 효과**   
코드의 가독성 향상   
연산자 우선순위 실수 방지   

```javascript
var a = 7 + 3 * 2;
a; // 13

a = (7 + 3) * 2;
a; // 20

2 * 3 > 4 + 5 && 6 / 3 == 2 || !false  // true

height >= 180 && gender == "male" || height >= 165 && gender == "female"

(height >= 180 && gender == "male") || (height >= 165 && gender == "female")

```
