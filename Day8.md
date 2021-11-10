# Java Collection 정리

Collection

- List
- Map
- Set
- Stack & Queue

## List - (`ArrayList`, `LinkedList`, `Vector`, `Stack`)

순서가 있는 자료구조

### `ArrayList`

가변 배열

**장점**

1. 배열이므로 인덱스를 통해서 특정 데이터에 빠른 접근 가능

**단점**

1. 생성된 배열의 공간이 다 찰 때마다 Copy 방식 → 지연 발생
2. 삭제시 Copy 후 순서를 당겨옴. → 지연 발생
3. 데이터가 많을수록 Copy 양이 증가 → 지연 발생
4. 결론 : 지연.

**사용 용도**

- 데이터의 양이 일관적이고 삽입, 삭제가 빈번하지 않은 경우
- 데이터의 접근 속도가 중요할 때

```java
import java.util.ArrayList;

ArrayList<String> texts = new ArrayList<>(); // 기본 배열 10으로 자동 지정됨.

texts.add("추가");
texts.set(0, "0번 인덱스에 set");
texts.size(); // 1
texts.add("추가")
texts.get(1); // 추가 
texts.remove(1)
//texts.remove(value) 도 가능 ex) texts.remove("추가")
```

## `LinkedList`

`Node`에 의해 데이터들이 연결되어 있는 리스트. → `연결리스트`라고도 함

**장점**

1. 데이터의 삽입이나 삭제 연산이 빠르다.

**단점**

1. 특정 데이터를 찾으려면 최초 생성 Node부터 차례로 Node 검색을 하기 때문에 접근 속도가 느림
2. LinkedList에 저장된 데이터가 100,000개라면 99,999 번째 데이터에 접근하려면 Node를 99,999번 이동해야 한다.

**사용 용도**

- 데이터에 접근하는 빈도보다 삽입, 삭제가 많을 경우에 사용한다.
- 맨 앞의 데이터 삭제나, 맨 뒤의 데이터 삭제가 빈번할 때 사용

```java
import java.util.LinkedList;

LinkedList<String> texts = new LinkedList<>();

texts.add("추가");
texts.set(0, "0번 인덱스 set");
texts.addFirst("시작");
texts.addLast("마지막"); // 시작, 0번 인덱스 set, 마지막
texts.size(); // 4
// texts.add(index, value) 도 가능
texts.removeFirst();
texts.removeLast();
```

## Map - (`HashMap`, `TreeMap`, `LinkedHashMap`)

key와 value를 가지며 key 값을 통해 value에 접근하는 것.

### `HashMap`

Hash Table을 이용하여 만드는 Map

key 와 value를 저장하며, key 를 이용하여 빠르게 데이터를 찾을 수 있음

- 특정 key는 해시 함수를 통하여 bucket에 접근할 수 있는 index로 변환됨.
- index를 이용하여 bucket에 접근.
- bucket에 맞는 index에 key와 value를 저장.

**특징**

- bucket은 배열 기반 구조
- 충분히 큰 데이터를 가지고 있을 경우, 충돌 시 저장방식을 LinkedList → TreeNode로 변경

**장점**

- key가 index로 변환되어 bucket에 대응하는 곳에 저장하기 때문에 값을 검색하는 것은 선형적으로 접근하는 ArrayList나 LinkedList대비 빠름. (제일 빠르다고 보면 됨)

**단점**

- bucket의 크기가 가득 찬 경우 더 큰 해시맵으로 변경되므로 지연시간이 발생할 수 있음
- 데이터를 저장하는데 필요한 메모리보다 훨씬 더 많은 메모리를 필요로 함
- HashMap에 저장된 key를 추출 시, 정렬되어 있지 않음

**사용 용도**

- index가 아닌 key를 이용하여 데이터 저장과 접근이 필요할 경우
- 데이터의 크기가 예상되는 경우
- 삽입 삭제가 빈번할 경우

**주의 할 점**

- 동일한 key 저장 시 기존 값이 소멸
- key는 대소문자 구분
- 다양한 참조 자료형을 key로 사용

```java
import java.util.HashMap;

// String key, String value
HashMap<String, String> map = new HashMap<>();

// 데이터 삽입
map.put("codelatte", "코드라떼");
map.put("kantata", "김철수");
map.put("cafe", "카페");

String value1 = map.get("codelatte");
// "코드라떼"

String value2 = map.get("cafe");
// "카페"

String value3 = map.getOrDefault("coffee", "커피");
// hashmap에 "coffee" 키가 존재하지 않을 경우 "커피"를 반환한다.

map.remove("kantata")
// key 값에 접근하여 데이터 삭제

for (String key : map.keySet()) {
    System.out.println(key);
}
// put 한 순서대로 key값이 출력되지 않고 랜덤하게 key값이 출력됨

for (String value : map.values()) {
    System.out.println(value);
}
// put 한 순서대로 value값이 출력되지 않고 랜덤하게 value값이 출력됨
```

### `TreeMap`

Red-Black Tree를 이용하여 만듬.

**장점**

- 값을 검색하는 것이 List대비 빠름
- key 값을 기준으로 오름차순 정렬됨
- HashMap 대비 필요한 메모리 양만 사용함

**단점**

- 삽입이나 삭제 시 Node를 재배치하는 연산이 발생
- HashMap보다 검색 속도가 느림
- null Key 불가능

**사용 용도**

- 저장되는 데이터 개수가 몇 개인지 예상되지 않는 경우
- 삽입 삭제가 빈번하지 않은 경우
- 정렬된 key가 필요할 때

```java
import java.util.TreeMap;

// String key, String value
TreeMap<String, String> map = new TreeMap<>();

// 데이터 삽입
map.put("codelatte", "코드라떼");
map.put("kantata", "김철수");
map.put("cafe", "카페");

String value1 = map.get("codelatte");
// "코드라떼"

String value2 = map.get("cafe");
// "카페"

String value3 = map.getOrDefault("coffee", "커피");
// treemap에 "coffee" 키가 존재하지 않을 경우 "커피"를 반환한다.

map.remove("kantata")
// key값 이용 삭제
```

```java
import java.util.TreeMap;

// String key, String value
TreeMap<String, String> map = new TreeMap<>();

// 데이터 삽입
map.put("2", "3");
map.put("3", "2");
map.put("1", "1");
map.put("4", "4");

// key 값을 출력
for (String key : map.keySet()) {
    System.out.println(key);
}
// "1", "2", "3", "4"

// value 값을 출력
for (String value : map.values()) {
    System.out.println(value);
}
// "1", "3", "2", "4" -> key 값 기준으로 정렬됨. value 기준으로는 정렬되지 않음
```

### `LinkedHashMap`

HashMap을 상속해서 만든 클래스 → HashMap의 특징을 가지고 있음

but `Node`객체를 `Enrty`객체로 감싸서 저장된 키의 순서를 보존

**장점**

1. HashMap의 장점 그대로 계승 ( 빠름)
2. key의 저장된 순서를 보존

**단점**

1. HashMap 단점과 동일

**사용 용도**

- key 또는 값의 저장순서가 중요할 때

```java
import java.util.LinkedHashMap;

// String key, String value
LinkedHashMap<String, String> map = new LinkedHashMap<>();

// 데이터 삽입
map.put("2", "2");
map.put("3", "3");
map.put("1", "1");
map.put("4", "4");

// key 값을 출력
for (String key : map.keySet()) {
    System.out.println(key);
}

// "2", "3", "1", "4"
// 저장 순서대로 출력
// key 값을 오름차순으로 하는 건 TreeMap
```

## Set - (`HashSet`, `TreeSet`, `LinkedHashSet`)

**Set은 중복된 원소가 존재하지 않는다**

### `HashSet`

HashMap을 이용하여 만들어져 있음

Set 이므로 중복 불가

순서가 뒤죽박죽

**특징**

1. Hash Table 구조 기반
2. HashMap을 이용하여 구현되므로, HashMap의 장점과 특징을 그대로 계승 → 정렬 x

**사용 용도**

1. index가 아닌 key를 이용하여 데이터의 저장과 접근이 필요한 경우
2. 데이터의 크기가 예상되는 경우
3. 삽입, 삭제가 빈번한 경우

```java
import java.util.HashSet;

// String value
HashSet<String> set = new HashSet<>();

// 데이터 삽입
set.add("코드라떼");
set.add("codelatte");
set.add("카페라떼");

boolean isExist = set.contains("codelatte");
// 있으면 true, 없으면 false

set.remove("카페라떼");
```

### `TreeSet`

TreeM을 이용하여 만들어져 있음

Set 이므로 중복 불가

key 값 기준으로 오름차순 정렬

**특징**

1. Tree 구조 기반
2. TreeMap을 이용하여 구현되므로, TreeMap의 장점과 특징을 그대로 계승

**사용 용도**

1. 저장되는 데이터의 개수가 몇 개인지 예상되지 않는 경우
2. 삽입과 삭제가 빈번하지 않을 때
3. 정렬된 값이 필요할 때

```java
import java.util.TreeSet;

// String value
TreeSet<String> set = new TreeSet<>();

// 데이터 삽입
set.add("codelatte");
set.add("코드라떼");

boolean isExist = set.contains("코드라떼");
// 있으면 true, 없으면 false

set.remove("코드라떼");
```

```java
import java.util.TreeSet;

// String value
TreeSet<String> set = new TreeSet<>();

// 데이터 삽입
set.add("1");
set.add("3");
set.add("2");
set.add("4");
set.add("2");
set.add("5");

for (String value : set) {
    System.out.println(value);
}

// "1", "2", "3", "4", "5"
```

### `LinkedHashSet`

HashSet을 상속받아 만든 클래스

LinkedHashMap을 이용하기 때문에 순서가 저장이 됨.

**순서**는 저장된 순서를 지킴.

TreeSet은 저장된 순서가 아닌 value값이 정렬되는  것.

```java
import java.util.LinkedHashSet;

// String value
LinkedHashSet<String> set = new LinkedHashSet<>();

// 데이터 삽입
set.add("codelatte");
set.add("코드라떼");
set.add("카페라떼");

boolean isExist = set.contains("roka");
// 있으면 true, 없으면 false

// 데이터 삭제
set.remove("카페라떼");
```

```java
import java.util.LinkedHashSet;

// String value
LinkedHashSet<String> set = new LinkedHashSet<>();

// 데이터 삽입
set.add("1");
set.add("23");
set.add("3");
set.add("14");
set.add("2");
set.add("5");

for (String value : set) {
    System.out.println(value);
}

// "1", "23", "3", "14", "2", "5"
```