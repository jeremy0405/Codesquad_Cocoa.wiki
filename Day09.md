## 자바 변수


### 기본 타입
byte, short, int, long


float, double


char


boolean

### 참조 타입
값이 아닌 주소값을 저장하고 있는 타입


new 를 통해 인스턴스를 만들 때.


`int[] a = new int[5]`

### 지역 변수
메소드 내에 있는 변수


자동으로 초기화가 되지 않아 값 입력 없이 출력하려고 하면 에러남.


### 전역 변수
class 내에 있는 변수


자동으로 초기화가 진행되어 숫자형인 경우 0, 문자형인 경우 null 이 자동으로 들어가 있음.


```java
public static void main (String[] args) {

	// 기본타입 지역변수
	// int타입의 지역변수 a에 값 4가 할당되었다.
	int a = 4;

	// 참조타입 지역변수 Jerry <- 휴먼 클래스의 인스턴스를 만들어서
	// 그 객체의 주소를 저장
	// 참조타입의 지역변수 Jerry가 Heap 영역의 Human 클래스를 만들어서
	// 그 객체의 주소를 저장하고 있다.
	Human Jerry = new Human ("Jerry", 26, 64 );

	// int 배열, 참조타입
	// Heap 에 배열 4개가 생기고 그 첫번째 주소를 b가 가지고 있음.
	// 참조타입의 지역변수 b가 Heap영역의 int 배열 4개 객체를 가르키고 있다.
	int[] b = new int[4];
	
	// Human 배열, 참조타입
	Human cocoas = new Human[5];

	for (int i = 0; i < 5; i++) {
		cocoas[i] = new Human();
	}
}
```
![KakaoTalk_20211111_165458761](https://user-images.githubusercontent.com/81368630/141264941-8ee26f12-c6f4-402e-936f-b4f13bef5c87.jpg)

### 멤버 변수
특정 객체(Class)와 연결된 변수.
```java
Class Person{
	//멤버 변수, 클래스 변수
	static int Legs;

	//멤버 변수, 인스턴스 변수
	//객체 생성시마다 각자 다른 값을 가진 수 있음
	// Jerry.age 와 Honux.age는 값이 다름
	int age;
	int weight;

	public Person(){
	}

	//메소드...
	//메소드...
}
```
`Legs`, `age`,`weight` 는 모두 멤버 변수이다.

#### 클래스 변수 (정적 멤버 변수)
멤버 변수 중 static이 선언되어 있어 값이 오직 하나만 있는 경우.


#### 인스턴스 변수
멤버 변수 중 객체가 생성될 때마다 값이 생성되는 변수.


static이 선언되어 있지 않음.

 ## Hounx Keyword
### Stream
- 장점 : 편함.
- 단점 : 느림.
___
### Static
#### Static 변수

스태틱 변수는 공통으로 한개만 생긴다.


**여러개의 객체가 생겨도 스태틱 변수는 한개**


스태틱 변수는 메소드 영역(스태틱 영역)에 있다.


클래스로더에 의해 스태틱 변수가 올라감.


**객체를 생성하지 않아도 Class에 선언된 스태틱 변수를 사용할 수 있음.**

#### Static 메소드

스태틱 메소드는 객체 없이 호출할 수 있다.


스태틱 메소드에서 스태틱 변수를 사용할 수 있다.


스태틱 메소드에서 인스턴스 변수 사용 불가
 
 
메인은 왜 public static void-> 객체 생성 없이 생성, return 값이 없음.

___

### 다형성 - `List k = new ArrayList();`
`<>` 제네릭이 선언되어 있지 않은 리스트 `k`를 만들었다.

리스트 `k`는 `Object`를 담을 수 있다.

```java
List k = new ArrayList();

k.add(honux);
k.add(cocoas[0]);
k.add(cocoas[3]);
k.add(new String("Hello"));
```
```java
for(int i = 0; i < 3; i++) {
	Human h = (Human) k.get(i);
}
```

아무거나 다 담을 수 있는 `k`를 계속 사용하게 되면 헷갈리고 오류가 발생할 가능성이 높음.


형변환(캐스팅)을 통해 해결할 수는 있지만 불편함. (굉장히 안좋은 코드)


**제네릭**이 이를 해결해 줄 수 있음
```java
List<Human> k = new ArrayList<>();

k.add(honux);
k.add(cocoas[0]);
k.add(cocoas[3]);
k.add(new String("Hello")); -> error
```

**왜 `ArrayList<Human> k = new ArrayList<>();` 이라고 안하는 걸까?**
- 굳이 `ArrayList`가 가지고 있는 고유 기능이 필요 없고 일반적인 리스트의 기능만 사용하면서 나중에 `ArrayList`가 아닌 다른 `LinkedList` 같이 변경이 편함. (코드의 유연성)






## Jun Keyword

### 트랜잭션
트랜잭션은 데이터베이스의 상태를 변환시키는 하나의 논리적인 기능을 수행하기 위한 작업의 **단위**이다.


한꺼번에 모두 실행되어야 할 **연산**이라고 생각해도 된다.


예를 들어 인터넷뱅킹 시 돈을 보내는 과정과 돈을 받는 과정은 한번에 일어나야 한다. 돈을 보냈지만 돈을 받는 과정에서 에러가 발생해 돈이 증발되는 경우는 있어서 안된다. 따라서 과정 중 문제가 생기면 `Rollback`을 하고 문제가 없다면 `Commit`을 하는 것이다. 

#### 특징 (ACID)
Atomicity (원자성)
- 트랜잭션의 연산은 데이터베이스에 모두 반영되거나 전혀 반영되지 않아야 함
- 트랜잭션 내의 모든 명령은 반드시 완벽히 수행되어야 하며 하나라도 오류 발생 시 `Rollback`해야 함.

Consistency (일관성)
- 트랜잭션이 실행을 성공적으로 완료하면 언제나 일관성 있는 데이터베이스 상태로 변환
- 시스템이 가지고 있는 고정요소는 트랜잭션 수행 전과 트랜잭션 수행 완료 후의 상태가 같아야 함

Isolation (독립성, 격리성)
- 둘 이상의 트랜잭션이 동시에 병행 실행되는 경우 어느 하나의 트랜잭션 실행중에 다른 트랜잭션의 연산이 끼어들 수 없다. ( 병렬 불가)
- 수행중인 트랜잭션은 완전히 완료될 때까지 다른 트랜잭션에서 수행 결과를 참조할 수 없다.

Durablility (영속성, 지속성)
- 성공적으로 완료된 트랜잭션의 결과는 시스템이 고장나더라도 영구적으로 반영되어야 한다.

### 데이터의 무결성
데이터의 정확성과 일관성을 유지하고 보증하는 것.


### 실패의 원자성
예외가 발생(오류가 발생)하더라도 객체 상태는 함수 호출 이전과 동일한 상태를 유지해야함.


### 정렬 하는 방법 -> filter, sort, lamda 사용
아직 이것을 공부할 수 있는 역량이 안됨.

미루자..


## Dan Keyword

### static method
실무에서는 생각보다 static 메소드를 사용할 일이 많지 않다.

- 정적 팩토리 메소드는 괜찮음.
- 범용 로직이라면 static 메소드들로만 이루어진 util 클래스를 만든다.
- 특화 로직이라면 static 메소드들로만 helper 클래스를 만든다.
- 혼용은 추천하지 않는다.
- 실무에서는 인터페이스를 많이 쓰는데, static 메소드는 만들 수가 없다.
- 현재의 편의와 성능을 위해서 istance method 와 static method 를 혼용해서 썻는데, 기능이 추가되어 interface 를 만들어야 되는 시점이 오면 어짜피 분리해야된다.


### soft delete
DB 데이터를 실제로 삭제하는 것이 아닌 데이터를 다른 공간에 보관하는 것을 말한다. (사실 사용자에게만 안보이도록 구현)

soft delete가 굉장히 많이 구현되는 도메인인 경우 1000개의 데이터 중 900개의 데이터가 soft delete가 되었다면 100개의 데이터를 보여주기 위해 너무많은 자원을 소비할 것이다. 따라서 이러한 경우에는 따로 delete table을 만들어야 한다. 하지만 보통의 경우 실무에서 soft delete를 많이 사용한다고 한다.


### stream
`map`, `foreach`,`collecton`,`distinct`,`reduce`