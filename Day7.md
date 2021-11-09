

# Day7

### 조건문, 반복문 이해하기
왜 반복문이 필요할까?
 - 안쓰면 코드가 길어진다. 하드코딩된다.

왜 조건문이 필요할까?
- 같은일만 반복하면 안되니까. 필터역할을 해줌.

CPU는 반복작업을 매우 잘하지만 시키는 것 외에 다른 것을 못한다.

과거에 Basic 언어(C 언어)에서는 반복문, 조건문, Go to 문 만으로 모든 코딩을 했었다. 

반복문, 조건문, Go to 문을 제어문이라고 한다.



### 함수 복습

Call by Value, Call by Reference의 핵심은 무엇인가?
- 스택 메모리를 참조하는 것과 힙 메모리를 참조하는 것이 다르다. 이 때문에 값이 일시적으로 또는 영구적으로 바뀌게 된다.

`return` 명령어가 가지는 의미
1. 메소드 종료
2. 호출한 쪽으로 값 반환

`return` 사용하는 이유
- 메소드끼리 상호작용을 하기 위해서 사용.

### 클래스와 객체
클래스란?
- 객체를 담는 그릇.

객체란?
- 세상에 있는 모든 것.
- 상태와 행동을 가지고 있음.

객체지향 프로그래밍이란?
- 객체와 객체가 행동을 하며 메시지를 주고 받는 것.

객체지향 프로그래밍의 장점
- 유지보수가 쉽다.
- 큰 규모도 개발하기 쉽다.

새로운 패러다임 ( 객체지향 -> 함수형 )
- 함수형 : 성능이 좋음 (인터넷의 발달로 유저가 많아짐에 따라 성능이 중요해짐)


### 지역변수와 static 변수
#### 지역변수
지역변수는 지역 안(메소드 내)에 있어서 그 영역이 끝나면 메모리에서 해제된다. 보안성이 뛰어나며 사용자가 직접 초기화해야 한다.

#### static 변수
static 변수는 컴파일 시 가장 먼저 메모리에 올라가고 어떠한 경우에도 초기화되지 않는 변수이다. 프로그램 종료 시에만 메모리에서 해제된다.


메모리에 고정되기 때문에 너무 많은 static 남용 시 메모리 혹은 프로그램 실행 속도에 영향을 준다.


나 같은 초보 개발자 입장에서는 static 변수 선언을 줄이는 것은 쉽지 않을 것 같다.

## 운영체제와 파일 IO
### 운영체제는 왜 학습해야 하는가
코딩은 OS 위에서 돌아간다. 이를 위해서는 해당 OS에 대한 이해가 있어야 한다.

### 파일 IO
인디안 이름 짓기에서 txt를 이용해서 파일 IO를 해 보았다. 사실 구글링을 통해 이해도 못한 채 코드를 작성했었는데 이 기회에 다시 한번 제대로 공부해봐야 겠다.

```java
//파일 입력
List cocoaList = new ArrayList<String>();
File f = new File("Path"); // ex) Path 설정 -> name.txt
Scanner s = new Scanner(f);
while(s.hasNext()) {
	String name = s.next();
	cocoaList.add(name);
}
```
```java
//파일 입출력
import java.io.*;
 
 
public class Main {
    public static void main(String[] args) throws IOException{
        File file=new File("test.txt");
        if(!file.exists())
            file.createNewFile();
         
        BufferedWriter bw=new BufferedWriter(new FileWriter(file));
         
        bw.write("Hello, world!");
        bw.newLine();
        bw.write("Hello, world!!");
        bw.newLine();
        bw.write("Hello, world!!!");
        bw.newLine();
        bw.close();
         
        BufferedReader br=new BufferedReader(new FileReader(file));
        String line=null;
        while((line=br.readLine())!=null)
            System.out.println(line);
             
        br.close();
    }
}
```


## 호눅스 키워드

### commit
한 메소드 마다 커밋을 하자.

`git commit -m "content"`
위와 같이 커밋을 하곤 했는데 호눅스가 제목 뿐 아니라 한 일까지 커밋에 작성하라고 말해주었다.

`git commit` 이후 i (insert)를 누른 후에 커밋메시지 작성 후 shift + z 두번 하여 저장한 후 git push 를 하면 여러줄 커밋이 된다.


### private 접근제어자
접근제어자는 `public`, `protected`, `default`, `private` 가 존재한다. 주로 public 과 private를 쓰게 되며 호눅스는 일단 private로 접근제어자를 설정하고 꼭 필요한 것들만 public으로 변경하는 것이 좋다고 했다.


### argument와 parameter 의 차이는?
|단어|번역  | 의미 |
|--|--|--|
|  Parameter|매개변수  | 함수와 메서드 입력 변수(Variable)명|
|Argument |전달인자, 인자 |함수와 메서드의 입력 값(Value) |

함수 정의 할 때 적는 것은 parameter


함수 호출 할 때 입력값은 argument

```java
int add (int a, int b) {
	return a + b;
}

add(1, 3);

a, b -> parameter
1, 3 -> argument
```

