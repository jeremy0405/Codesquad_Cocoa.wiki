
# Day6

### 미션 구현
- 홀짝 게임
- 가계부

method를 활용하는 것이 많이 능숙해졌다. 하지만 아직 class 를 통해 객체지향적인 설계를 하는것은 많이 힘들다.


실제로 가계부를 객체지향 설계로 시도하다가 하나도 구현 못하고 바로 method로 구현을 했다.


코드라떼의 메모장 강의를 들었으니 다시 한번 시도할 예정.

___

객체 공부를 많이 했다.
공부만 했을 뿐 이 것을 실전에서 활용할 수 있을지는 미지수이다.

### Override
```java
public class Dog {
	protected String color;
	
	private void eat() {
		System.out.println("먹는다");
	}
	
	void bite() {
		System.out.println("앙!");
	}

	protected void bark() {
		System.out.println("왈왈!");
	}
}

```
```java
public class Jindodog extends Dog {
	
	public void bite() {
		System.out.println("와작");
	}

	public void bark() {
		System.out.println("컹컹!");
	}
}
```
```java
Dog dog1 = new Dog();
dog1.bite();	// "앙"
dog1.bark();	// "왈왈!"

Dog dog2 = new Jindodog();
dog2.bite();	// "와작"
dog2.bark();	// "컹컹!"
```
private 지시자로 선언된 클래스는 자식 클래스에서 접근할 수 없고 오버라이드도 할 수 없다.


부모 클래스의 메서드를 오버라이드시 접근제어 지시자는 부모 클래스에서 선언된 접근제어 지시자보다 더 공개된 범위의 접근제어 지시자로만 변경이 가능.


부모 `default` -> 자식 `default`, `protected`, `public`


부모 `protected` -> 자식 `protected`, `public`

변수는 오버라이드 불가!!

`super`  를 통해 부모에게 접근 가능.

```java
public class Dog {
	String color = "흰색"
}
```
```java
public class Jindodog extends Dog {
	String color = "갈색"
}
```

```java
Dog dog1 = new Jindodog();
dog1.color	// 흰색

Jindodog dog2 = new Jindodog();
dog2.color	// 갈색
super.color // 흰색
```

___
### 추상클래스와 인터페이스
1. 추상 클래스는 생성자를 정의할 수 있으나 interface는 정의할 수 없다.
2. 추상 클래스나 interface는 인스턴스를 생성하지 못한다.
3. 추상 클래스의 추상 메서드는 `abstract` 키워드가 선언되어 있어야 한다.
4. 추상 클래스의 추상 메서드는 `private` 키워드를 선언할 수 없다.
5. interface에 선언되는 변수는 모두 `public static final`이 생략되어 있다.
6. interface에 선언되는 메서드 중 `default` 메서드도 아니고 `static` 메서드도 아니면 모두 `public abstract` 메서드이다.
7. interface에 선언되는 `default`메서드나 `static`메서드는 모두 `public`이며 생략되어 있다.
8. 추상 클래스나 interface를 확장 또는 구현하는 클래스는 반드시 추상 메서드를 Override 해야하며 구현체가 존재해야 한다.
9. 클래스나 추상 클래스를 확장하려면 `extends` 키워드를 사용하고 interface를 구현하려면 `implements` 키워드를 사용한다.
10. 추상 클래스는 하나만 `extends` 가능하지만 interface는 여러개를 `implements` 가능하다. 또한 추상 클래스와 interface 모두 Override하는 것이 가능하다.  
