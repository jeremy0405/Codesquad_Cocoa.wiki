
# Day4

### 자바의 데이터 타입

#### primitive 타입
| 자료형 | 키워드 | 기본값 | 크기 | 범위 |
|--|--|--|--|--|
| 정수 |byte  | 0 | 1 byte | -128~127 |
| 정수 |short  | 0 | 2 byte  | -32768 ~ 32767|
| 정수 |int  | 0 | 4 byte  | -21 억 ~ 21 억  |
| 정수 |long  | 0 | 8 byte  | 엄청큼  |
| 실수 |float  | 0.0 | 4 byte  | 소수부 6자리 |
| 실수 |double  | 0.0 | 8 byte  | 소수부 15자리 |
| 문자 |char  |/u0000  |2 byte   | 0~65535 (유니코드) |
| 논리  |boolean  |  |JVM dependent  | true(1) false(0) |

값을 변경하면 메모리 값이 바로 변경됨.
```java
int a = 10;
a = 20;
System.out.println(a);
```
`20` 이 출력되며 한개의 메모리에 10이 덮어씌워져서 20이 저장되어 있음


primitive 타입으로 선언된 변수에 값이 저장되는 과정

operand stack에 리터럴이 일시적으로 적재된 후 변수에 저장될 때는 형변환을 통해 변수에 저장됨.

정수는 기본적으로 4 byte 크기로 스택 메모리 공간에 저장되고 실수는 8 byte 크기로 저장되게 된다.

하지만 Long 과 float 타입의 경우에는 정수이지만 8 byte, 실수이지만 4 byte 이므로 리터널에 Long 변수와 float 변수임을 알 수 있도록 아래와 같이 접미사를 붙여야 한다.
```java
long a = 10000000000000L;
float b = 3.141592F;
```

#### 객체
세상에 존재하는 모든 것은 객체이다.

new 로 생성되는 것들.

변수, 데이터 구조, 함수, 메서드 등이 될 수 있으며 식별자가 참조하는 메모리의 값.

#### String ( Immutable 객체)
자바에서 String type 은 Immutable 로서 값을 바꿀 수 없다.
```java
String a = "First";
a = "Second";
System.out.println(a);
``` 
위와 같이 실행 시 `Second` 가 출력된다.

String a 값이 "Second"로 바꼇다고 착각할 수 있으나 사실은 a가 가르키는 메모리 주소 값이 바뀐 것 일 뿐 String tpye으로 First는 여전히 Heap 영역 메모리에 저장되어 있다.
___

### 재귀
재귀란 "원래의 자리로 되돌아가거나 되돌아옴" 이라는 뜻을 가지고 있다. 

프로그래밍에서도 재귀함수를 사용하는 경우가 있는데 함수 내에서 또 다시 자신을 호출하는 것을 의미한다.

예를 들어 피보나치 수열이 가장 유명하다.
`0 1 1 2 3 5 8 13 21 34 55 89`
```java
public static int fibonacci(int n) {
	if( n <= 1){
		return n;
	} else {
		return fibonacci(n - 1) + fibonacci(n - 2);
}

public static void main (String[] args) {
	int n;
	System.out.println(fibonacci(n));
}
```

___

### 클래스와 객체
- 클래스와 객체의 차이는 무엇인가
클래스는 객체를 만들 수 있는 틀이다.

객체는 세상에 존재하는 모든 것이라고 생각하면 된다.

객체는 data( age)를 가지고 있고 Operation( eatTTeokguk)을 한다.
```java
class Monster{
	int age = 10;
	public static void eatTTeokguk(){
		this.age += 1;
	}
}
```
```java
Monster J = new Monster();
Monster H = new Monster();
Monster S = new Monster();
```
`new` 키워드를 통해 생성된 객체를 인스턴스라고 부른다. (J, H, S)

각 J, H, S 인스턴스는 Heap 영역에서 별도의 메모리 공간에 존재하게 된다. 


- 객체의 수명은?
참조되지 않은 객체는 GC(Gabage Colleter)가 수거해간다.


- 객체의 메모리 공간
객체는 Heap 영역에서 생성되며 메모리주소값으로 참조된다.

### 자료구조의 기초 (Collection Framework)
- Collection Framework 에는 List, set, map 등이 있으며 `java.util` 패키지에 포함되어 있다.

- 자바에서 가장 많이 사용하는 자료구조는?
List를 95%이상 사용한다고 말해주었다. 왜 많이 쓰이는지 List를 공부하면서 이해해보자.

- 배열
  - 인덱스를 가진 데이터의 집합
  - 메모리에 연속적으로 저장됨
  - 랜덤엑세스가능
  - 중간에 삽입 삭제 어려움
  - 크기가 고정됨 -> 엄청 불편함
  - 
```java
int[] arr = new int[10];
```

- 리스트
  - 인덱스 없이 순차적으로 저장된 데이터의 집합
  - 메모리에 분산되어 저장된다.
  - 랜덤엑세스 불가능
  - 중간에 삽입삭제 어려움
  - 크기가 가변적으로 변함

왜 리스트를 직접 사용하면 안됨?
>리스트가 인터페이스이기 때문에 어레이리스트 사용해야함.
리스트 인터페이스로 구현한 클래스들은 `ArrayList, LinkedList, Vector, Stack` 등이 존재한다.
아직은 잘 모르겠음. 좀 더 공부 필요

**ArrayList**
장점
- 배열이기 때문에 인덱스를 통해 특정 데이터에 빠른 접근 가능
단점
- 배열의 기본공간(10)이 꽉 찰 때마다 새로운 배열을 생성한 후 Copy 하는 과정에서 지연이 발생
- 배열의 데이터를 삭제 시 Copy 하는 방식으로 데이터를 수정하므로 지연 발생
- 데이터가 많아질수록 Copy 때문에 지연시간이 점점 늘어남

```java
ArrayList<String> Str= new ArrayList<String>(30);	// 길이 30
ArrayList<String> Str2= new ArrayList();	// 타입 생략 가능 길이 생략 가능 default 값 10

Str.add("딸기");
Str.add("포도");
Str.add("사과");
int size = Str.size();		// 3

Str.add(0,"배");	// add(index, String); -> 배 딸기 포도 사과
Str.set(0,"귤");
Str.remove(1)		// remove 딸기		-> 귤 포도 사과
Str.remove("사과");	// remove(index)는 빠름 but remove(value)는 느림 -> 귤 포도
					// ArrayList<Integer>인 경우에는 remove(index) 만 되는 것으로 보임
String s = Str.get(1);	// 포도
```
[ArrayListMethod](https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/ArrayList.html "말풍선이 이렇게 하는거였나?")

___
### 인터페이스

동일한 목적 하에 동일한 기능을 수행하게끔 강제하는 것이다.

자바의 다형성을 극대화하여 개발코드 수정을 줄이고 프로그램 유지보수성을 높이기 위해 사용한다.
```java
public interface Bank {
	// 상수
	public int MAX = 10000;
	
	// 추상메소드
	void withDraw(int price);
	void deposit(int price);

	// 정적 메소드 -> 강제
	static void auth(String bankName){
		//내용 있음.		
	}
}
```
위와 같은 bank 인터페이스를 사용하면 시중에 있는 모든 은행이 withDraw와 deposit 추상메소드를 오버라이딩하여 재구현하여 동일 목적 하에 동일한 기능을 수행하게 만들 수 있다.

정적 메소드인 auth 는 금융결제원(제일높은 상위기관)에서 정한 규칙(메소드) 대로 사용해야 한다.


#### 다형성이란?
- 다형성은 하나의 객체 인스턴스가 여러가지 자료형을 가질 수 있는 것
- 다형성은 is-a 관계
- 다형성의 관점에서 자식 객체는 부모 객체가 될 수 있으나 부모 객체는 자식 객체가 될 수 없다.
- 자식 객체는 부모 객체의 성질을 가지고 메모리 공간에 적재된다.
- 객체의 형 변환은 형 변환하는 자료형으로 사용하겠다는 의미만 존재
- instaneof라는 연산자를 통해 is-a 관계가 맞는지 확인할 수 있다.

is - a 관점
- ~~개 is a 리트리버~~
- 리트리버 is a 개

개의 속성 : 색깔
개의 행위 : 깨물다, 짖는다

리트리버의 속성 : 색깔
리트리버의 행위 : 깨물다, 짖는다, 수영하다

불독의 속성 : 색깔
불독의 행위 : 깨물다, 짖는다, 침흘린다

```java
public class Dog {
	protected String color;

	pulbic void bite(){
		System.out.println("깨물다");
	}
	pulbic void bark(){
		System.out.println("짖다");
	}	
}

public class Retriever extends Dog {
	public void swim() {
		System.out.println("수영하다");
	}
}

public class Bulldog extends Dog {
	public void slaver() {
		System.out.println("침흘리다");
	}
}

```
```java
Retriever Nori = new Retriever();
Dog Nori = new Retriever();

Dog dog = new Dog();
Nori = (Retriver) dog; // 형변환 에러발생.

Nori instanceof Retriver // true
Nori instanceof Dog // true
Nori instanceof Bulldog // flase

```

객체의 형변환 이해 못함.


