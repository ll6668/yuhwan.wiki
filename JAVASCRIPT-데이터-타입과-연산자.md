#CHAPTER 03 - 자바스크립트 데이터 타입과 연산자

## 3.1 자바스크립트 기본 타입
######JavaScript는 느슨한 타입 체크 언어이다. 엄격한 타입 체크 언어인 C언어는 변수 선언시 변수에 저장할 데이터에 종류에 따라 float, int, char 등의 예약어를 이용해서 변수의 데이터 타입을 지정한다. 그러나 JavaScript는 var라는 한 가지 키워드로만 변수를 선언한다.
*++기본 타입++ - 숫자, 문자열, 불린값을 비롯해 NULL과 undefined라는 타입이 있다. 그 자체가 하나의 값을 나타낸다.*
```javascript
//숫자 타입
var intNum = 10;
var floatNum = 0.1;

//문자열 타입
var singleQuoteStr = 'single quote string';
var doubleQuoteStr = "double quote string";
var singleChar = 'a';

//불린 타입
var boolVar = true;

//undefined 타입
var emptyVar;

//null 타입
var nullVar = null;

console.log(
    typeof intNum,
    typeof floatNum,              
    typeof singleQuoteStr,
    typeof doubleQuoteStr,
    typeof boolVar,
    typeof nullVar,
    typeof emptyVar
    //typeof 연산자는 피연산자의 타입을 리턴한다.
);


[출력 결과]
number number string string boolean object undefined
```
###3.1.1 숫자
######C언어의 경우 정수냐 실수냐에 따라 int, long, float, double 등과 같은 다양한 숫자 타입이 존재하지만, 자바스크립트는 하나의 숫자형만 존재한다.

```javaScript
var num = 5/2;

console.log(num); // 출력값 (2.5)
console.log(Math.floor(num)); // 출력값 (2)

--C언어에서 할 경우 소수 부분을 버린 2가 출력되지만 자바스크립트에서는 5와 2가 둘 다 정수가 아닌 실수로 취급되므로 소수 부분까지 출력된 2.5가 결과값이 된다.
```

###3.1.2 문자열
######문자열은 ('), (")로 생성한다. 자바스크립트에서는 C언어의 char 타입과 같이 문자 하나만을 별도로 나타내는 데이터 타입은 존재하지 않는다. 한 개의 문자를 나타내려면 길이가 1인 문자열을 사용해야 한다.  ==한 번 정의된 문자열은 변하지 않는다.==

```java
//str 문자열 생성
var str = 'test';
console.log(str[0],str[1],str[2],str[3]); // 출력값 (test)

//문자열 첫 글자를 대문자로 변경?
str[0] = 'T';
console.log(str); // 출력값 (test)

-- 자바스크립트에서는 한 번 생성된 문자열은 읽기만 가능하지 수정은 불가능하다.
```

###3.1.3 불린값
######boolean 타입 출력된다.

###3.1.4 null과 undefined
###### '값이 비어있음'을 나타낸다. 자바스크립트 환경 내에서 기본적으로 값이 할당되지 않은 변수는 undefined 타입이며, undefined 타입의 변수는 변수 자체의 값 또한 undefined이다. 이처럼 자바스크립트에서 undefined는 타입이자, 값을 나타낸다는 것에 주의.

```java
var nullVar = null;

console.log(typeof nullVar === null); // 출력값 (false)
console.log(nullVar == null); // 출력값 (true)

-- 일치 연산자(===)를 이용해 변수의 값을 직접 확인해야 한다.
```
## 3.2 자바스크립트 참조 타입(객체 타입)
######숫자, 문자열, 불린값, null, undefined 같은 기본 타입을 제외한 모든 값은 객체다. 따라서 배열, 함수, 정규표현식 등도 모두 결국 자바스크립트 객체로 표현된다.
######자바스크립트에서 객체는 단순히 '이름(key) : 값(value)' 형태의 프로퍼티들을 저장하는 컨테이너다. 기본 타입은 ++하나의 값만을 가지는 데 비해++, 참조 타입인 객체는 ++여러 개의 프로퍼티들을 포함할 수 있다.++ 그리고 기본 타입의 값을 포함하거나, 다른 객체를 가리킬 수도 있다. 프로퍼티를 메서드라 부름.

###3.2.1 객체 생성
######자바스크립트의 객체 생성 방법은 크게 세 가지가 있다. 하나는 기본 제공 Object() 객체 생성자 함수를 사용하는 방법이고, 그리고 객체 리터럴을 이용하는 방법, 생성자 함수를 이용하는 방법이 있다.

###3.2.1.1 Object() 생성자 함수 이용
######내장 Object() 생성자 함수를 제공한다.
```java
// Object()를 이용해서 foo 빈 객체 생성
var foo = new Object();

// foo 객체 프로퍼티 생성
foo.name = 'foo';
foo.age = 30;
foo.gender = 'male';

console.log(typeof foo); // 출력값 (object)
console.log(foo); // 출력값 { name : 'foo', age: 30, gender: 'male'}
```

###3.2.1.2 객체 리터럴 방식 이용
###### 리터럴이란 용어의 의미는 표기법이라고 생각하면 된다. 따라서 객체를 생성하는 표기법을 의미한다.
###### 중괄호({})를 이용해서 객체를 생성한다. {} 안에 아무것도 적지 않은 경우는 빈 개체가 생성되며, 중괄호 안에 "프로퍼티 이름":"프로퍼티 값" 형태로 표기하면, 해당 프로퍼티가 추가된 객체를 생성할 수 있다.
```java
// 객체 리터럴 방식으로 foo 객체 생성
var foo = {
	name : 'foo',
    age : 30,
    gender : 'male'
};

console.log(typeof foo);  // 출력값 (object)
console.log(foo); // 출력값 {name : 'foo', age : 30, gender : 'male'}
```

###3.2.2 객체 프로퍼티 읽기/쓰기/갱신
######객체의 프로퍼티에 접근 하려면 다음과 같이 두 가지 방법을 사용한다.
- 대괄호([]) 표기법
- 마침표(.) 표기법

```java
// 객체 리터럴 방식을 통한 foo 객체 생성
var foo = {
	name : 'foo',
    major : 'computer science'
}

// 객체 프로퍼티 읽기
console.log(foo.name); // 출력값 (foo)
console.log(foo['name']); // 출력값 (foo)
console.log(foo.nickname); // 출력값 (undefined)

// 객체 프로퍼티 갱신
foo.major = 'electronics engineering';
console.log(foo.major); // 출력값 (electronics engineering)
console.log(foo['major']); // 출력값 (electronics engineering)

//객체 프로퍼티 동적 생성
foo.age = 30;
console.log(foo.age); 출력값 (30)

//대괄호 표기법만을 사용해야 할 경우
foo['full-name'] = 'foo bar';
console.log(foo['full-name']); // 출력값 (foo bar)
console.log(foo.full-name); // 출력값 (NaN)
console.log(foo.full); // 출력값 (undefined)
console.log(name); // 출력값 (undefined)
```

###3.2.3 for in 문과 객체 프로퍼티 출력
######for in 문을 사용하면, 객체에 포함된 모든 프로퍼티에 대해 루프를 수행할 수 있다.
```java
//객체 리터럴을 통한 foo 객체 생성
var foo = {
	name : 'foo',
    age : 30,
    major : 'computer science'
};

// for in 문을 이용한 객체 프로퍼티 출력
var prop;
for (prop in foo){
	console.log(prop, foo[prop])
}  // 출력결과 name foo
			  age 30
              major 'computer science'
```

### 3.2.4 객체 프로퍼티 삭제
###### 자바스크립트에서는 객체의 프로퍼티를 delete 연산자를 이용해 즉시 삭제할 수 있다. 주의할 점은 delete 연산자는 객체의 프로퍼티를 삭제할 뿐, 객체 자체를 삭제하지는 못한다는 것이다.

```java
//객체 리터럴을 통한 foo 객체 생성
var foo = {
	name : 'foo',
    nickname : 'babo'
};

console.log(foo.nickname); // 출력값 (babo)
delete foo.nickname;  // 출력값 (nickname 프로퍼티 삭제)
console.log(foo.nickname); // 출력값 (undefined)

delete foo;		// 출력값 (foo 객체 삭제 시도)
console.log(foo.name);		//출력값 (foo)
```

## 3.3 참조 타입의 특성
###### 자바스크립트에서는 기본 타입인 숫자, 문자열, 불린값, null, undefined 5가지를 제외한 모든 값은 객체다. 배열이나 함수 또한 객체로 취급된다. 이러한 객체를 참조 타입이라고 부른다. 모든 연산이 실제 값이 아닌 참조값으로 처리되기 때문이다.
```java
var objA = {
    val : 40
};
var objB = objA;

console.log(objA.val);  // 40
console.log(objB.val);  // 40

objB.val = 50;
console.log(objA.val);  // 50
console.log(objB.val);  // 50
```

###3.3.1 객체 비교
###### 동등 연산자(==)를 사용하여 두 객체를 비교할 때도 객체의 프로퍼티값이 아닌 참조값을 비교한다는 것에 주의해야 한다.
```java
var a = 100;
var b = 100;

var objA = { value: 100 };
var objB = { value: 100 };
var objC = objB;

console.log(a == b);  // true
console.log(objA == objB); // false
console.log(objB == objC); // true
```

###3.3.2 참조에 의한 함수 호출 방식
######기본 타입의 경우는 ++값에 의한 호출(Call By Value)방식++으로 동작한다. 즉, 함수를 호출할 때 인자로 기본 타입의 값을 넘길 경우, 호출된 함수의 매개변수로 복사된 값이 전달된다. 때문에 함수 내부에서 매개변수를 이용해 값을 변경해도, 실제로 호출된 변수의 값이 변경되지는 않는다.
######객체와 같은 참조 타입의 경우 함수를 호출할 때 ++참조에 의한 호출(Call By Reference)방식++으로 동작한다. 즉, 함수를 호출할 때 인자로 참조 타입인 객체를 전달할 경우, 객체의 프로퍼티값이 함수의 매개변수로 복사되지 않고, 인자로 넘긴 객체의 참조값이 그대로 함수 내부로 전달된다. 때문에 함수 내부에서 참조값을 이용해서 인자로 넘긴 실제 객체의 값을 변경할 수 있는 것이다.

```java
var a = 100;
var objA = { value: 100 };

function changeArg(num, obj) {
    num = 200;
    obj.value = 200;

    console.log(num);
    console.log(obj);
}

changeArg(a, objA);

console.log(a);
console.log(objA);
```

##3.4 프로토 타입
######자바스크립트의 ++모든 객체는 자신의 부모 역할을 하는 객체와 연결되어 있다.++ 이것은 마치 객체지향의 상속 개념과 같이 부모 객체의 프로퍼티를 마치 자신의 것처럼 쓸 수 있는 것 같은 특징이 있다.
######자바스크립트에서는 이러한 부모 객체를 프로토타입 객체(프로토타입)라고 부른다.
```java
var foo = {
    name: 'foo',
    age: 30
};

console.log(foo.toString());

console.dir(foo);
```

##3.5 배열
######배열은 자바스크립트 객체의 특별한 형태다.

###3.5.1 배열 리터럴
######배열 리터럴은 자바스크립트에서 새로운 배열을 만드는 데 사용하는 표기법이다. 객체 리터럴이 중괄호({})를 이용한 표기법이었다면, 배열 리터럴은 대괄호([])를 사용한다.

```java
// 배열 리터럴을 통한 5개 원소를 가진 배열 생성
var colorArr = ['orange', 'yellow', 'blue', 'green', 'red'];
console.log(colorArr[0]); // orange
console.log(colorArr[1]); // yellow
console.log(colorArr[4]); // red
```
###### 객체 리터럴에서는 프로퍼티 이름과 프로퍼티값을 모두 표기해야 하지만, 배열 리터럴에서는 ++각 요소의 값++만을 포함한다.
###### 객체가 ++프로퍼티의 이름++으로 대괄호나 마침표 표기법을 이용해 해당 프로퍼티에 접근했다면, 배열의 경우는 앞 예제처럼 대괄호 내에 접근하고자 하는 원소에 ++배열 내 위치 인덱스값++을 넣어서 접근한다.

###3.5.2 배열의 요소 생성
######배열도 동적으로 배열 원소를 추가할 수 있다. 자바스크립트 배열의 경우는 값을 순차적으로 넣을 필요 없이 아무 인덱스 위체에나 값을 동적으로 추가할 수 있다.

```java
// 빈 배열
var emptyArr = [];
console.log(emptyArr[0]); // undefined

// 배열 요소 동적 생성
emptyArr[0] = 100;
emptyArr[3] = 'eight'
emptyArr[7] = true;
console.log(emptyArr); // [100, undefined × 2, "eight", undefined × 3, true]
console.log(emptyArr.length); // 8
```

###3.5.3 배열의 length 프로퍼티
######length 프로퍼티는 배열의 원소 개수를 나타내지만, 실제로 배열에 존재하는 원소 개수와 일치하는 것은 아니다. length 프로퍼티는 ++배열 내에 가장 큰 인덱스에 1을 더한 값이다.++

```java
var arr = [];
console.log(arr.length); // 0

arr[0] = 0; // arr.length = 1
arr[1] = 1; // arr.length = 2
arr[2] = 2; // arr.length = 3
arr[100] = 100;
console.log(arr.length); // 101
```

######배열의 length 프로퍼티는 코드를 통해 명시적으로 값을 변경할 수도 있다.
```java
var arr = [0, 1, 2];
console.log(arr.length); // 3

arr.length = 5;
console.log(arr); // [0, 1, 2]

arr.length = 2;
console.log(arr); // [0, 1]
console.log(arr[2]); // undefined
```

###3.5.3.1 배열 표준 메서드와 length 프로퍼티
######배열 메서드는 length 프로퍼티를 기반으로 동작하고 있다. push() 메서드는 인수로 넘어온 항목을 배열의 끝에 추가하는 자바스크립트 표준 배열 메서드다.
```java
// arr 배열 생성
var arr = ['zero', 'one', 'two'];

// push() 메서드 호출
arr.push('three');
console.log(arr); // [‘zero’, ‘one’, ‘two’, ‘three’]

// length 값 변경 후, push() 메서드 호출
arr.length = 5;
arr.push('four');
console.log(arr);
```

###3.5.4 배열과 객체
######자바스크립트에서는 배열 역시 객체다. 하지만 배열은 일반 객체와는 약간 차이가 있다.
```java
// colorsArray 배열
var colorsArray = ['orange', 'yellow', 'green'];
console.log(colorsArray[0]); // orange
console.log(colorsArray[1]); // yellow
console.log(colorsArray[2]); // green

// colorsObj 객체
var colorsObj = {
    '0': 'orange',
    '1': 'yellow',
    '2': 'green'
};
console.log(colorsObj[0]); // orange
console.log(colorsObj[1]); // yellow
console.log(colorsObj[2]); // green

// typeof 연산자 비교
console.log(typeof colorsArray); // object
console.log(typeof colorsObj);  // object

// length 프로퍼티
console.log(colorsArray.length); // 3
console.log(colorsObj.length); // undefined

// 배열 표준 베서드
colorsArray.push('red'); // ['orange', 'yellow', 'green', 'red']
colorsObj.push('red'); // Uncaught TypeError: Object #<Object> has no method 'push'
```

#####객체는 Object.prototype을 상속 받지만 배열은 Array.prototype을 상속 받고 Array.prototype의 부모는 Object.prototype이다.

###3.5.5 배열의 프로퍼티 동적 생성
######배열도 자바스크립트 객체이므로, 인덱스가 숫자인 배열 원소 이외에도 객체처럼 동적으로 프로퍼티를 추가할 수 있다.
```java
// 배열 생성
var arr = ['zero', 'one', 'two'];
console.log(arr.length); // 3

// 프로퍼티 동적 추가
arr.color = 'blue';
arr.name = 'number_array';
console.log(arr.length); // 3

// 배열 원소 추가
arr[3] = 'red';
console.log(arr.length); // 4

// 배열 객체 출력
console.dir(arr);
```
#####배열에 동적 프로퍼티가 추가될 경우는 배열의 length 값이 3으로 바뀌지 않는다는 것이다. 그런 다음 다시 arr[3]에 배열 원소를 추가했을 때 length 값이 4로 바꼈음을 확인할 수 있다. 즉, ++배열의 length 프로퍼티는 배열 원소의 가장 큰 인덱스가 변했을 경우만 변경된다.++

###3.5.6 배열의 프로퍼티 열거
######객체는 for in 문으로 프로퍼티를 열거한다고 설명했다. 이렇게 되면 불필요한 프로퍼티가 출력될 수 있으므로 되도록 for 문을 사용하는 것이 좋다.

```java
// 배열 생성
var arr = ['zero', 'one', 'two'];

// 프로퍼티 동적 추가
arr.color = 'blue';
arr.name = 'number_array';

// 배열 원소 추가
arr[3] = 'red';

for (var prop in arr) {
    console.log(prop, arr[prop]);
}

for (var i=0; i<arr.length; i++) {
    console.log(i, arr[i]);
}
```

[출력 결과]
0 zero
1 one
2 two
3 red
color blue
name number_array

0 "zero"
1 "one"
2 "two"
3 "red"

###3.5.7 배열 요소 삭제
######배열도 객체이므로, 배열 요소나 프로퍼티를 삭제하는 데 delete 연산자를 사용할 수 있다.

```java
var arr = ['zero', 'one', 'two', 'three'];
delete arr[2];
console.log(arr); // ["zero", "one", undefined × 1 , "three"]
console.log(arr.length); // 4
```
#####delete 연산자는 해당 요소의 값을 undefined로 설정할 뿐 원소 자체를 삭제하지는 않는다. 때문에 보통 배열에서 요소들을 완전히 삭제할 경우 자바스크립트에서는 splice() 배열 메서드를 사용한다.

```java
var arr = ['zero', 'one', 'two', 'three'];

arr.splice(2, 1);
console.log(arr); // ["zero", "one", "three"]
console.log(arr.length); // 3
```

###3.5.8 Array() 생성자 함수
######생성자 함수로 배열과 같은 객체를 생성할 때는 반드시 new 연산자를 같이 써야 한다는 것을 기억해야 한다.

```java
var foo = new Array(3);
console.log(foo); // [undefined, undefined, undefined]
console.log(foo.length); // 3

var bar = new Array(1, 2, 3);
console.log(bar); // [1, 2, 3]
console.log(bar.length); // 3
```

###3.5.9 유사 배열 객체
######자바스크립트에서는 length 프로퍼티를 가진 객체를 유사 배열 객체라고 부른다. 다음 예제에서 객체 obj는 length 프로퍼티가 있으므로 유사 배열 객체다. 

```java
var arr = ['bar'];
var obj = {
    name : 'foo',
    length : 1
};

arr.push('baz');
console.log(arr);  // ['bar', 'baz']

obj.push('baz');  // Uncaught TypeError: Object #<Object> has no method 'push'
				  // apply() 메서드를 사용하면 객체지만 표준 배열 메서드를 활용하는 것이 가능하다.
```

## 3.6 기본 타입과 표준 메서드
######기본 타입의 값들에 대해서 객체 형태로 메서드를 호출할 경우, 이들 기본값은 메서드 처리 순간에 객체로 변환된 다음 각 타입별 표준 메서드(다음 예제의 경우 toExponential()이나 charAt())를 호출하게 되는 것이다.

```java
// 숫자 메서드 호출
var num = 0.5;
console.log(num.toExponential(1)); // '5.0e-1'

// 문자열 메서드 호출
console.log("test".charAt(2)); // 's'
```
#####toExponential()는 숫자형 메서드로 숫자를 지수 형태의 문자열로 변환한다. 표준 문자열 메서드 charAt()은 문자열에서 인자로 받은 위치에 있는 문자를 반환한다.

## 3.7 연산자
###3.7.1 연산자
######+ 연산자는 더하기 연산과 문자열 연결 연산을 수행한다.

```java
var add1 = 1 + 2;
var add2 = 'my ' + 'string';
var add3 = 1 + 'string';
var add4 = 'string' + 2;

console.log(add1); // 3
console.log(add2); // my string
console.log(add3); // 1string
console.log(add4); // string2
```

###3.7.2 typeof 연산자
######typeof 연산자는 피연산자의 타입을 문자열 형태로 리턴한다. null과 배열이 'object'라는 점, 함수는 'function'이라는 점에 유의해야 한다.

###3.7.3 =.= (동등) 연산자와 ===(일치) 연산자
###### (=.=) 연산자는 비교하려는 피연산자의 타입이 다를 경우에 타입 변환을 거친 다음 비교한다. (===) 연산자는 피연산자의 타입이 다를 경우에 타입을 변경하지 않고 비교한다.

```java
console.log(1 == '1'); // true
console.log(1 === '1'); // false
```

###3.7.4 !! 연산자
######!!의 역할은 피연산자를 불린값으로 변환하는 것이다
```java
console.log(!!0); // false
console.log(!!1); // true
console.log(!!'string'); // true
console.log(!!'');
console.log(!!true);
console.log(!!false);
console.log(!!null);
console.log(!!undefined); // false
console.log(!!{}); // true
console.log(!![1,2,3]); // true
```