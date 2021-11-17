
## Files, Path
shell 구현 문제에서 아직도 감이 안온다. 구현한 사람들의 코드를 봐도 감이 오지 않는다. shell에서 `exec()`를 통해 원래 있는 윈도우의 cmd 명령을 실행하는 것은 구현했지만 이게 맞는지 모르겠다. `exec()`를 사용하면 copy, mkdir, rmdir, dir 과 같은 기능은 사용 가능하지만 cd 와 같이 빌트인 명령어는 사용이 안된다.


David (TA)가 빌트인 명령은 직접 구현해야 한다고 말해주었지만 역시나 어떻게 해야 할 지 막막하기만 하다. 아직 이번주 시간이 많이 남았으니 계속 부딪혀보려고 한다.


shell에서 cd와 같은 기능을 구현하기 위해서는 Files과 Path에 대해 알고 있어야 한다.


### Path
```java
Path p = Paths.get("").toAbsolutePath();
p.getRoot();
p.getName(int idx);
p.getParent();
p.getFileName();
```


### Files
파일 생성, 존재유무 확인, 복사 등을 할 수 있는 클래스
```java
Files.exists(Path p);
Files.isDirectory(Path p);
Files.isFile(Path p);

Files.createDirectory(Path p);
Files.createFile(Path p);

Files.copy(Path path1, Path path2);
```


## LocalDate, LocalTime
한글시계와 달력을 만들면서 사용했던 `LocalDate`, `LocalTime` 클래스를 다시 한번 정리해볼려고 한다.

**들어가기 전**
- Calendar, Date 클래스를 통해서도 시간과 날짜를 표현이 가능하다. 왜 Calendar나 Date 클래스보다 LocalDate, LocalTime, LocalDateTime을 사용해야 하는 것일까?
	 1. 불변 객체가 아니다. -> set으로 변경이 가능 (악의적인 조작 가능)
	 2. 상수 필드 남용
	 3. 헷갈리는 월 지정 - 1월이 0으로 표현
	 4. 일관성 없는 요일 상수 - 일요일이 0일때도, 1일때도 있음
	 5. Date와 Calendar 객체의 역할 분담 -> 생성비용이 비쌈

### LocalDate
```java
LocalDate now = LocalDate.now();
LocalDate date = LocalDate.of(int year, int month, int dayOfMonth);

getYear(); // int year 반환
getMonth(); // Month enum (JANUARY, FEBRUARY, ...)
getMonthValue(); // 1, 2, 3, ... , 12
getDayOfYear(); // 년의 몇 번째 일 ex 1 ~ 365
getDayOfMonth(); // 월의 몇 번째 일 ex 1 ~ 31
getDateOfWeek(); // 요일 (MONDAY, TUESDAY, ...)
```


### LocalTime
```java
LocalTime currentTime = LocalTime.now();
LocalTime targetTime = LocalTime.of(int hour, int minute, int second, int nanoOfSecond);
// of() 는 오버로딩이 되어 있음
// of(int hour, int minute) 까지만 해도 됨.

int getHour() //시간
int getMinute() //분
int getSecond() //초
int getNano() //나노초
```

### LocalDateTime
LocalDateTime 시간,날짜 동시에 필요할 때 사용. LocalDate와 LocalTime을 더한 것이다. 명령어도 공유.
```java
LocalDateTime currentDateTime = LocalDateTime.now();
LocalDateTime targetDateTime = LocalDateTime.of(int year, int month, int dayOfMonth, int hour, int minute, int second, int nanoOfSecond);
```


출처: [https://jeong-pro.tistory.com/163](https://jeong-pro.tistory.com/163) [기본기를 쌓는 정아마추어 코딩블로그]
