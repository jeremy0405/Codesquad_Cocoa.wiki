## AWT
AWT는 Abstract Window ToolKit의 약자로 GUI 프로그래밍을 위한 도구이다.


Java로 구현하지 않고 OS의 컴포넌트를 사용한다는 특징이 있다. (Swing은 Java로 구현)


AWT는 만들기가 쉽지만 느리고 무겁다는 특징이 있고 Swing은 만들기가 힘들지만 빠르고 가볍다는 특징이 있다.


호눅스가 알려준 [자바의 정석 2판 AWT](https://codechobo.tistory.com/6)로 공부를 진행하고 있다.


(자바의 정석 AWT pdf    70 / 118 까지 공부)

### AWT 구현순서
- Container : 프로그램의 창의 역할 (Frame, Panel, Dialog, Window, ScrollPane)
- Component : 실제로 Container 위에 올려져서 화면 구성을 담당 (Button, TextField, CheckBox, List, Choice, Scrollbar TextArea)
- Event : 컴포넌트에서 구현하는 로직

### 주요 컴포넌트

#### Frame
titlebar, 최소화, 최대화, 닫기 버튼을 가진 윈도우
```java
Frame f = new Frame(Stirng title);
f.setSize(int width, int height);
f.setLayout(new FlowLayout());

f.add(component)
f.add(new Button("버튼"));

f.setVisible(true);
```

#### Button
버튼 컴포넌트
```java
Button b1 = new Button("버튼1");
Button b2 = new Button("버튼2");
b1.setSize(100,50);
b1.setLocation(100,75);
b2.setSize(100,50);
b2.setLocation(200,75);

f.add(b1);
f.add(b2);
f.setVisible(true);
```

#### Choice
```java
Choice day = new Choice();
day.setSize(100, 50); 
day.setLocation(100, 70);

day.add("SUN");
day.add("MON");
day.add("TUE");
day.add("WED"); 
day.add("THU"); 
day.add("FRI"); 
day.add("SAT"); 

day.setSize(100, 50); 
day.setLocation(100, 70);

f.add(day);
f.setVisible(true);
```

#### List
```java
List selectOne = new List(3);		// 단일선택
List selectMany = new List(3, true);	// 다중선택

selectOne.setLocation(20,40);
selectOne.setSize(100, 120);
selectOne.add("1");
selectOne.add("2");
selectOne.add("3");

selectMany.setLocation(150, 40); 
selectMany.setSize(100,120); 
selectMany.add("1"); 
selectMany.add("2"); 
selectMany.add("3");

f.add(selectOne);
f.add(selectMany);
f.setVisible(true);
```

#### Label
화면에 글자를 표시 (설명이나 메시지를 화면에 나타냄)
```java
Label id = new Label("ID :");
id.setBounds(50, 50, 30, 10);
// setBounds(x, y, width, height)

Label pwd = new Label("Password :"); 
pwd.setBounds(50, 65, 100, 10); 

f.add(id); 
f.add(pwd); 
f.setVisible(true);
```

#### Checkbox / CheckboxGroup
```java
Label q1 = new Label("라벨1");
Checkbox news = new Checkbox("news", true); // 기본선택
Checkbox sports = new Checkbox("sports");   // 선택안되있음
Checkbox movies = new Checkbox("movies");
Checkbox music = new Checkbox("music");
f.add(news);
f.add(sports);
...

// CheckboxGroup은 중복선택 불가.
CheckboxGroup group1 = new CheckboxGroup(); 
Checkbox movie1 = new Checkbox("1번", group1, true);  // 체크되있음
Checkbox movie2 = new Checkbox("2번", group1, false); // 체크안되있음
Checkbox movie3 = new Checkbox("3번", group1, false);
f.add(movie1);
...
```

#### TextField
```java
TextField id = new TextField(10);
TextField pwd = new TextField(10);
pwd.setEchoChar('*');

f.add(id);
f.add(pwd);
f.setVisible(true);
```

#### TextArea
```java
TextArea comments = new TextArea("열면 적혀 있는 텍스트", 10, 50);
// text, row, col
f.add(comments); 
comments.selectAll();


setEditable(boolean b);
getSelectedText();
selectAll();
getText();

```

#### Canvas
빈 평면 공간을 제공하는 컴포넌트
```java
Canvas c = new Canvas(); 
c.setBackground(Color.pink); 
c.setBounds(50, 50, 150, 100);
// int x, int y, int width, int height
```


#### Panel
Panel은 컨테이너이고 자신이 다른 컨테이너에 포함 될 수 있다.


Frame과 달리 titlebar나 버튼이 없고 단지 비어있는 평면공간만을 가지고 있다.
```java
Panel p = new Panel(); 
p.setBackground(Color.green);
p.setSize(100, 100); 
p.setLocation(50, 50); 
p.add(new Button("OK");  

f.add(p);
f.setVisible(true);
```
#### ScrollPane
컨테이너로서 단 하나의 컴포넌트만을 포함시킬 수 있다.


제한된 공간에서 크기가 큰 컴포넌트를 화면에 나타낼 때 사용한다.
```java
Frame f = new Frame("ScrollPaneTest"); 
f.setSize(300, 200); 

ScrollPane sp = new ScrollPane(); 

Panel p = new Panel(); 
p.setBackground(Color.green); // Panel green . 의 배경을 으로 한다 
p.add(new Button("1")); 
p.add(new Button("2")); 
p.add(new Button("3")); 

sp.add(p);

f.add(sp);  
f.setVisible(true);
```

#### Dialog
화면에 메시지 창을 나타냄. 에러 또는 확인메시지를 받을 때 사용

```java
Frame f = new Frame("Parent"); 
f.setSize(300, 200);

// parent Frame을 f로 하고, modal을 true로 해서 필수응답 Dialog로 함.
Dialog info = new Dialog(f, "Information", true); info.setSize(140, 90); 
info.setLocation(50, 50);
info.setLayout(new FlowLayout()); 
Label msg = new Label("This is modal Dialog", Label.CENTER); Button ok = new Button("OK"); 
info.add(msg); 
info.add(ok); 

f.setVisible(true); 
info.setVisible(true); // -> info 처리를 하지 않으면 frame 이용 불가
// false로 하면 info 처리 안해도 frame 이용 가능.
```




#### Menubar, Menu, MenuItem, PopupMenu

Menubar 에 Menu 들이 들어감.


Menu는 여러가지의 MenuItem 또는 Menu를 가질 수 있음


PopupMenu 는 마우스 오른쪽 클릭시 나타나는 메뉴


Menubar 설계와 똑같이 PopupMenu 설계하면 됨.



### Layout
![image](https://user-images.githubusercontent.com/81368630/142875500-28dd7ced-1a62-4119-821c-237f029936dd.png)

[출처-자바의 정석 2판 AWT](https://codechobo.tistory.com/6)
#### BorderLayout
North, South, East, West, Center 로 나누고 각 영역에 하나의 컴포넌트만을 배치

#### FlowLayout
컴포넌트의 추가 순서에 따라 왼쪽에서 오른쪽으로 자동으로 배치

#### GridLayout
표와 같이 배치 (계산기 숫자 누르는거 생각하면 됨)

#### CardLayout
여러 화면을 슬라이드로 구성
```java
Frame f = new Frame("카드레이아웃");
CardLayout card = new CardLayout(10,10);
				// 컨테이너 와의 수평 간격, 수직 간격
f.setLayout(card);


// add 시 1, 2, 3 과 같이 이름을 붙여야 한다.
f.add(component, "1");
f.add(component, "2");
f.add(component, "3");

// 슬라이드 넘기는 법.
card.next(f);
card.previous(f);
card.last(f);
card.first(f);

f.setVisible(true);
card.show(f,"1");	// 1번 component를 초기에 보여줌
```
