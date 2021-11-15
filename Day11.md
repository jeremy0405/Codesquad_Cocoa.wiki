
## 셸 vs 커널
컴퓨터의 제일 내부에는 하드웨어가 있다. 사용자의 명령어가 컴퓨터의 가장 깊숙히 있는 하드웨어를 제어하기 위해서는 몇 가지 단계를 거쳐야 한다.

사용자 명령 -> shell(해석) -> kernel(명령 수행 후 결과 전송) -> shell(해석) -> 사용자 (결과 확인)

### kernel
커널은 운영체제의 핵심으로 소프트웨어와 하드웨어간의 커뮤니케이션을 관리하는 프로그램이다. 운영체제에서 가장 중요한 구성요소로 입출력을 관리하고 소프트웨어로부터의 요청을 하드웨어가 처리 할 수 있도록 변환하는 역할을 한다.

### shell
사용자와 운영체제간에 대화를 가능하게 해주는 명령어 해석기 역할을 한다.

## ![shell, kernel](https://t1.daumcdn.net/cfile/tistory/27552535590AB2BB0F)



## 프로세스와 쓰레드
동작하고 있는 프로그램을 프로세스라고 한다. 보통 한 개의 프로세스는 한 가지의 일을 하지만, 쓰레드를 이용하여 한 프로세스 내에서 두 가지 또는 그 이상의 일을 동시에 할 수 있다.

### 프로세스
- 사전적 의미
  - 컴퓨터에서 연속적으로 실행되고 있는 컴퓨터 프로그램
  - 메모리에 올라와 실행되고 있는 프로그램의 인스턴스

- 특징
  - 프로세스는 각각 독립된 메모리공간(Code, Data, Stack, Heap)을 할당받는다.
  - 기본적으로 프로세스당 최소 1개의 스레드를 갖는다.
  - 각 프로세스는 별도의 주소 공간에서 실행되며, 한 프로세스는 다른 프로세스의 변수나 자료구조에 접근 할 수 없다.
  - 한 프로세스가 다른 프로세스의 자원에 접근하기 위해서는 프로세스 간에 통신(IPC, inter-process communication)을 사용해야 한다.

### 쓰레드
- 사전적 의미
  - 프로세스 내에서 실행되는 여러 흐름의 단위
  - 프로세스의 특정한 수행 경로
  - 프로세스가 할당받은 자원을 이용하는  실행의 단위

- 특징
  - 프로세스 내에서 각각 Stack만 따로 할당받고 Code, Data, Heap 영역은 공유
  - 한 프로세스 내에서 동작되는 여러 실행의 흐름으로, 프로세스 내의 주소 공간이나 자원들을 같은 프로세스 내에 쓰레드끼리 공유하면서 실행됨
  - 각각의 쓰레드는 별도의 레지스터와 스택을 갖고 있지만, 힙 메모리는 서로 공유함. (힙 영역은 모두 읽기, 쓰기 가능)
 
```java
public class Task implements Runnable {
    private long sum = 0;
    private final long from; // ~에서
    private final long to; // ~ 까지

    public Task(long from, long to) {
        this.from = from;
        this.to = to;
    }
 
    public void run() {
    // 쓰레드가 실행할 작업
        for (long i = from; i <= to; i++) {
            if (0 == i%2) {
                sum += i;
            }
        }
    }

    public long getSum() {
        return sum;
    }
}



public class Main {

    public static void main(String[] args) {
		// 계산해야 할 작업
		try{
			Task task1 = new Task(0, 500000000);
			Task task2 = new Task(500000001, 1000000000);

			// 스레드의 생성
			Thread threadA = new Thread(task1);
			Thread threadB = new Thread(task2);

			// 스레드 실행
			threadA.start();
			threadB.start();
		
			threadA.join();
			threadB.join();
		} catch (InterruptedException e) {
			e.printStackTrace();
		}

    }
}
```



## 프로세스 lifecycle
구성 단계
- 생성 : 디스크에서 메모리로 프로그램을 올리고 실행 준비를 하는 상태
- 준비 : 순서에 맞춰 처리를 기다리는 상태
- 수행 : 작업이 처리되고 있는 상태
- sleep(=blocked) : 프로세스가 잠시 어떠한 조건에 의해 작업이 이뤄질 수 없는 상태로 그 조건이 해결되기를 기다리는 상태
- 종료



