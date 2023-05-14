### Number
숫자를 나타내는 자료형   
64bit로 **실수와 정수** 모두 표현 가능   
   
정상적이지 않는 숫자나 표현할 수 없는 범위의 수를 표시하는 NaN, Infinity   
- 1 / 0 == Infinity   
NaN을 반환하는 연산에는 다섯 가지 종류가 있습니다.   
   
숫자로 변환 실패 (예시: parseInt("blabla"),    
1. Number(undefined)와 같은 명시적인 것 또는 Math.abs(undefined)와 같은 암시적인 것)   
2. 결과가 허수인 수학 계산식 (예시: Math.sqrt(-1))   
3. 정의할 수 없는 계산식 (예시: 0 * Infinity, 1 ** Infinity, Infinity / Infinity, Infinity - Infinity)
4. 피연산자가 NaN이거나 NaN으로 강제 변환되는 메서드 또는 표현식 (예시: 7 ** NaN, 7 * "blabla") - 이것은 NaN이 전염성 있다는 것을 의미합니다.
5. 유효하지 않은 값이 숫자로 표시되는 기타 경우 (예시: 잘못된 [날짜](https://developer.mozilla.org/ko/docs/Web/JavaScript/Reference/Global_Objects/Date) new Date("blabla").getTime(), "".charCodeAt(1))   
   
- NaN과 NaN의 동작은 JavaScript에서 발명한 것이 아닙니다. 부동 소수점 산술의 의미(NaN !== NaN 포함)는 [IEEE 754](https://en.wikipedia.org/wiki/Double_precision_floating-point_format)에 의해 지정됩니다. NaN의 동작은 다음과 같습니다.   
   
### parseInt, parseFloat 명령어
문자열 "1" 과 1 은 다름   
명령어 뒤에 따라오는 괄호 안에 있는 문자열의 앞에서부터 Number를 인식함    
- "158.31입니다." 를 매개변수에 포함시켜도 158.31 'Number'를 추출해냄   
- "문자열 더하기 158.31 입니다." 를 매개변수에 포함시키면 Nan 'Number'이 출력된다.(문자열이 앞에있으면 NaN)   

   
