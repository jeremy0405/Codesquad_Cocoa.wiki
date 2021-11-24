
## Honux Keywords

### 추상화란?
필요한 것을 최소한 가져오는 것.


### AWT
AWT -> Abstract Window Toolkit


Window를 만들기 위해 필요한 것을 최소한 가져온 Toolkit.


장점 : 운영체제의 종류를 가리지 않음.


단점 : 원래 가지고 있는 기능 100% 구현 불가. (추상화된 Toolkit 이기 때문)


### AWT Event 처리 구성요소
1. 이벤트 소스 : 컴포넌트 (이벤트가 발생)
2. 이벤트 핸들러 : 이벤트를 처리하는 곳 (함수나 메소드로 내가 코딩해줘야 함)
3. 이벤트 리스너 : 이벤트 감지 / 소스와 핸들러를 연결

각 컴포넌트에 `addWindowListner(new WindowListner())` 와 같이 리스너와 이벤트 핸들러(추상 메소드 또는 인터페이스) 가 구현되어 있다. 다 구현하기 힘드므로 Adapter가 존재해 필요한 메소드만 구현해도 된다.


___
### Event 처리하는 코딩 방법
1. 익명 클래스
2. 내부 클래스 or 별도의 클래스
3. 상속

#### 익명 클래스
```java
addMouseMotionListener(new MouseAdapter() {
	@Override  
	public void mouseDragged(MouseEvent me) {  
	if (isCuv) {  
	dx1 = me.getX();  
	dy1 = me.getY();  
	repaint();  
	}  
  }
});
```

바로 구현을 해서 다시는 사용하지 못함. (참조값이 저장된 참조변수가 없기 때문)



자바는 함수를 일급객체로 취급하지 못하지만 익명 클래스를 사용하면 메서드를 감싼 익명클래스를 넘길 수 있다. (익명 클래스 객체의 참조값(주소값)을 넘기는 것)

#### 내부 클래스
클래스 안에서만 사용되는 클래스를 내부 클래스로 구현해서 사용.

```java
public class DrawFrame extends Frame {
	int x1,x2,y1,y2;

	public DrawFrame(String title){
		super(title);
		addMouseListener(new MouseGetter());
	}
	
	private class MouseGetter extends MouseAdapter {  //내부클래스
		  @Override  
		  public void mousePressed(MouseEvent e) {  
		  x1 = e.getX();  
		  y1 = e.getY();  
		  }  
		  @Override  
		  public void mouseReleased(MouseEvent e) {  
		  x2 = e.getX();  
		  y2 = e.getY();  
		  repaint();  
		  }  
	}
}
```
※ Adapter 란 인터페이스를 비어있게 구현해놓은 것(`{ }`으로 모든 메소드를 구현 할 필요가 없어 필요한 메소드만 구현할 수 있게 만들어놓은 클래스를 말한다. 

### 상속
위의 예제에서 MouseAdapter 를 통해 `mousePressed(), mouseReleased()` 메소드를 구현했다. 이처럼 상속을 통해 이벤트를 구현할 수 있다.



## 더 공부해야 할 것
인터페이스는 매개변수로 들어갈 수 있음 (익명 클래스로 구현 안해도 들어가진다는데..? 이해안됨)


메소드는 매개변수로 들어갈 수 없음 -> 자바에서 메소드는 일급객체가 아니기 때문.
