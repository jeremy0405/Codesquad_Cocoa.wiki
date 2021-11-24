## 그림판 구현
오늘 미션으로 그림판을 구현했다. 그림판을 구현하기 위해 공부한 내용을 기록하려고 한다.


**초기 설계**


MenuBar - Menu - MenuItem 순으로 계속 트리구조로 얹으며 메뉴를 누르면 사각형 - 검은색 or 빨간색 과 같이 사각형, 검은색을 활성화 하려고 했다. MenuItem에는 리스너가 있지만 Menu에 리스너가 없어 갈아엎었다. 그 이후 버튼으로 할지 CheckBox로 할지 고민하다가 CheckBox로 하게 되었다.

### paint()
컴포넌트에 그림을 그릴 수 있는 메소드. Component 클래스에 정의되어 있어 모든 Component에서 사용이 가능하다.
```java
public void paint (Graphics g){
}
```
Graphics 객체에는 각 컴포넌트의 그래픽 정보가 있어 `g.drawLine(x1,y1,x2,y2)`와 같이 선을 긋거나 문자 출력, 사각형, 원 등을 그릴 수 있게 해준다.


AWT에서 paint()는 호출하지 않아도 자동으로 AWT 쓰레드에 의해 호출되기 때문에 직접 호출할 필요가 없다.


화면이 갱신되어야 할 상황이 생기면 `paint()` 또는 `update()`를 호출해서 화면을 갱신하게 된다. -> 한번 paint() 한 후에 새로운 것을 paint()하려고 하면 기존의 그림이 사라지게 된다.(화면에 한가지 draw만 가능함.. 그림판을 구현하기에는 적절하지 않음 아래의 `update()`를 통해 해결 가능)

### update()
직선 또는 도형을 한개만 출력하고 싶지 않다면 `update()` 를 수정해서 컴포넌트 영역을 지우지 않도록 해야 한다.
```java
public void update(Graphics g) { 
	paint(g); 
}
```
이로써 여러개의 직선과 여러개의 도형을 한 화면에 출력할 수 있게 된다.

### repaint()
화면이 다시 그려지도록 하는 메소드이다. `repaint()` 가 호출되면 다음과 같이 작동한다.


`repaint()` -> `update(Graphics g)` -> `paint(Graphics g)` 


나의 경우는 마우스 이벤트를 입력 받은 후에 이미지를 화면에 출력해야 할 때 마우스 이벤트 입력 내부에 `repaint()`를 호출해서 이미지를 출력하도록 했다.


직선, 도형을 그리고자 `addMouseListener`를 사용해야 했고 곡선을 그리고자(마우스 좌클릭을 누른상태로 이동하면 그림이 그려지도록)`addMouseMotionListener` 를 사용해야 했다.


이 과정에서 MouseListener 내부에서도 repaint(), MouseMotionListener 내부에도 repaint()를 호출해야 하는 상황에서 한번의 마우스 입력으로 2번 repaint가 호출되면서 프로그램이 원하지 않게 작동하게 되었다. 변수를 따로 할당해도 문제가 계속되어 repaint() 전에 조건문을 통해 마우스 모션이 필요할 때만 repaint()를 하도록 변경해 해결할 수 있었다.
