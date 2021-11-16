# Day12

## 호눅스 키워드

### 백엔드 개발자의 필수 지식

1. 자바
2. 스프링
3. 데이터베이스
4. HTTP (네트워크)
5. 운영체제
6. 자료구조
7. 알고리즘
8. OOP
- OOP 책 추천
    - 스프링 입문을 위한 자바 객체 지향의 원리와 이해
    - 객체지향 사실과 오해
    - 오브젝트
    - 토비의 스프링
    - 이펙티브 자바
    
- 좋은 강의
    - 인프런 김영한님, 백기선님 강의

---

### 운영체제 사용하는 이유

1. 하드웨어 제어
2. 하드웨어 보호

컴퓨터의 중요한 하드웨어 : CPU, RAM, STORAGE


운영체제는 인터페이스를 제공한다. 캠브릿지 영어사전에 인터페이스는 다음과 같이 정의되어 있다.


a connection between two pieces of electronic equipment, or between a person and a computer


a situation, way, or place where two things come together and affect each other


즉 인터페이스는 서로 상호작용하는 두 물체의 경계면 정도라고 생각하면 된다.


유저와 하드웨어 사이의 경계면  / 프로그램과 하드웨어 사이의 경계면


우리는 운영체제의 인터페이스를 통해 하드웨어를 직접 제어하지 않고도 컴퓨터를 사용할 수 있게 된다.


우리는 Shell을 통해 명령을 하면 Shell이 명령을 해석해서 Kernel에 보내고 Kernel이 하드웨어를 제어 후 결과를 Shell로 보낸다. Shell이 결과를 해석하여 사용자에게 결과를 보여준다. 이런 일련의 과정을 OS가 수행해주어 사용자가 하드웨어를 제어할 수 있게 해준다.

---

### Hashtable / HashMap 차이

Hashtable 은 1.0부터 있던 기능이다. Map 인터페이스를 상속받아 구현되어 Map의 키와 값으로 데이터를 관리하는 특징을 가지고 있다.


HashMap 은 1.2에 생긴 기능으로 Hashtable과 유사하게 Map 인터페이스를 상속받아 구현되었다.


차이점

|  | Hashtable | HashMap |
| --- | --- | --- |
| null | 불가능 | 가능 |
| Thread-Safe | 가능 | 불가능 |
| Performance | Slow than HashMap | Fast |

![https://blog.kakaocdn.net/dn/mjVFA/btqZBcPCt5e/iwtcUaOcIBEQiCRXIvqEjK/img.jpg](https://blog.kakaocdn.net/dn/mjVFA/btqZBcPCt5e/iwtcUaOcIBEQiCRXIvqEjK/img.jpg)

출처 : https://techvidvan.com/tutorials/java-collection-framework/

---

### 프로세스, 쓰레드


프로세스란 실행중인 프로그램이다. (메모리 공간에 있음)


프로세스는 각각 독립된 메모리 영역 (Code, Data, Stack, Heap 구조)를 할당받는다.


쓰레드란 프로세스 내에서 실행되는 여러 흐름의 단위이다. 즉 하나의 프로세스에서 여러개의 쓰레드가 동작 가능하다. (비동기)


쓰레드는 프로세스 내에서 Stack만 할당받고 Code, Data, Heap 영역은 공유한다.

---

### 오토박싱, 오토언박싱

1.5 이전 오토박싱

```java
List<Integer> list = new ArrayList<>();
list.add(new Integer(10));
list.add(new Integer(20));
list.add(new Integer(30));
```

1.5 이후 (오토박싱 도입)

```java
List<Integer> list = new ArrayList<>();
list.add(10);
list.add(20);
list.add(30);
```

컴파일러가 자동으로 기본타입을 래퍼 클래스로 변환해주는 것을 `오토박싱`이라고 한다.


반대로 컴파일러가 자동으로 형변환 해주는 것을 `오토언박싱`이라고 한다.


1.5 이전 오토언박싱

```java
int beforeAutoUnBoxing = (int) list.get(0);
```

1.5 이후 (오토언박싱 도입)

```java
list autoUnBoxing = list.get(0);

System.out.println(10 - list.get(1));
```

---

### 타입 추론 (var)

for each 문에서 활용하면 편하게 사용할 수 있을 것 같다.


알아서 타입을 맞춘다.

```java
Map<Integer, String> map = new HashMap<>();

map.put(100, "value");
map.put(40, "value2");
map.put(50, "value3");

for (var v : map.entrySet()) {
    System.out.println("Key : " + v.getKey() + " : " + v.getValue());
}

/* var 의 실제 타입 : Entry<Integer, String> -> 빡세다.. var이 편함.
for (Entry<Integer, String> v : map.entrySet()) {
    System.out.println("Key : " + v.getKey() + " : " + v.getValue());
}
*/

// Key : 50 : value3
// Key : 100 : value
// Key : 40 : value2
// HashMap 이므로 넣은 순서 또는 key값에 따른 정렬따위는 없다.
```