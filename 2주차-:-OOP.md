# 객체지향 요약
* 객체지향은 확장성과 재사용성이 뛰어나다. 여러가지 좋은 특성이 있다. 객체 지향은 사고이며 방법론이므로 객체지향언어가 아니라고 해서 객체지향 프로그래밍을 하지 못한다는 말이 아니다. 다만 객체지향 언어로 객체지향 프로그래밍을 더 쉽게 더 잘 할 수 있다는 이야기이다.

* 비객체지향 언어로 객체지향 프로그램을 만들 수 있지만 99.9% 불가능하다. 객체지향 프로그램을 쉽게 만들 수 있는 객체지향 언어로 프로그래밍을 하는 것 이다.

* ** object(객체), class(클래스), instance(인스턴스), abstraction(추상화), inheritance(상속), encapsulation(캡슐화), polymorphism(다향성), message(메시지), interface(인터페이스) **

# object (객체)
* 객체지향 프로그래밍은 객체 간의 상호작용으로 만들어진 프로그램이다. 그렇기 때문에 객체지향에서 객체는 아주 중요하다.

![image](https://github.com/user-attachments/assets/ac10a467-3970-4179-be0a-1e01a9df13d3)



## 객체란
* 프로그래밍에서 객체란 관련성 있는 데이터(상태)와 관련성 있는 동작(기능, 함수)의 묶음이다.
* 물리적 객체 : 현실 세계에서 보고 만질 수 있는 
* 개념적 객체 : 개념적인
단, 프로그램에서 객체를 굳이 분류할 필요는 없다. 필요에 따라 사용하거나 사용하지 않는다.

### 객체의 구조
object는 두가지의 구성요소를 갖는다.

* 정적인 요소 : 상태, 속성, 아는 것, 변수
* 동적인 요소 : 행위, 연산, 메소드, 하는 것, 함수 

![image](https://github.com/user-attachments/assets/8d8ed157-c7c1-4be2-92a7-c4114bc784c2)

* 특징
     * 객체는 독립적으로 존재하며 다른 객체와 구분된다.

# class (클래스)
class란 **상태와 그 상태(데이터, 속성)를 다루는 행동들(메소드, 연산)의 집합** 이다

클래스는 객체들의 **공통된 개념을 표현하고 정의** 하기 때문에 객체의 **template(틀)** 이라고도 한다.
객체지향에서 'object'와 'class'는 꼭 구분하고 사용해야 한다. class는 개념이고 정의이며, object는 class의 instance(실채)이다.

# abstraction (추상화)
abstraction이란 공통된 요소나 중요한 기능을 간추려 내는 작업을 의미한다.

프로그래밍에서 추상화한 형식을 ADT(Abstract Data Type)이라 한다. 사용자가 정의했다고 해서 UDT(User Definition Type)라고 한다.
객체지향은 클래스를 ADT나 UDT라 한다. 객체지향의 클래스는 'ADT + 알파(다향성, 상속 등)'이다.

# inheritance (상속)
상속은 하위 클래스가 상위 클래스의 모든 특성(속성과 행동(메소드))을 이어받는 것을 말한다. 객체지향에서 상속은 코드 재사용의 가장 기본적인 내용이다.
상속에서 추상적이고 일반적인 클래스를 상위 클래스(super class), 부모 클래스(parent class)라 하며 구체적인 클래스를 하위 클래스(sub class), 자식 클래스(child class)라 한다.
메소드의 두 가지 상속 : 인터페이스(interface) 상속과 구현(implementation) 상속 

# encapsulation (캡슐화)
캡슐화는 크게 두가지 개념을 가지고 있다.
* 하나의 단위로 묶는 개념 : 객체는 속성과 행동을 가지고 다른 객체와 고유하게 구분되어 독립적으로 존재한다. 이때 속성과 행동을 묶어 다른 객체와 고유하게 구분하는 것이 캡슐화이다.
* 정보은닉(information hiding)의 개념 : 객체의 불필요한 세세한 내용은 객체 사용자에게 노출 시키지 않는 개념이다. 객체는 속성과 행도으로 이루어지므로 이 객체의 속성과 행동에서 객체 사용자에게 꼭 필요한 것만 노출하는 것이다. 객체를 사용하는 클라이언트 입장에서는 객체의 세세한 내용을 알 필요 없이 객체와 소통(통신)하므로 객체를 사용하고 다루기가 쉽고 객체도 객체 자신을 변경하고 확장하기 쉽다.

# polymorphism (다향성)
다향성은 상호 관련된 객체들을 동일한 방식으로 다루는 개념이다.

같은 메시지에 대해 자신의 객체가 어떻게 반응해야 하는지 아는 것을 의미한다.
메소드 호출 시 정확한 객체의 메소드가 호출되는것을 말한다.

# message (메시지)
객체는 메시지를 사용하여 다른 객체와 상호 작용(통신, 소통) 한다.
 
![image](https://github.com/user-attachments/assets/ace52f8b-39c1-43e3-95a2-049e3e3e5fe4)

```
class Car {
        private string owner;
        private int speed;
        public void SpeedUp() { speed += 10; }
        public void SpeedDown() { speed += 10; }
    }
    class Person {
        Car myCar = new Car();
        public void EnjoyLife() {
            Car c = new Car();
            c.SpeedUp();
            c.SpeedDown();
        }
        public void Drive() {
            myCar.SpeedUp();
        }
    }
    class Program {
        static void Main(string[] args) {
            Person per = new Person();
            per.EnjoyLife();
	   per.Drive();
        }
    }
```

# interface (인터페이스)
인터페이스는 큰 의미로 두 객체 간의 소통 역할을 하는 중재자를 의미한다.
객체지향에서 인터페이스는 객체의 내부와 외부, 서버와 클라이언트 사이의 중계자 역할을 하는 친구이다. 중계자 역할을 하는 것은 **외부에 공개된 메소드들** 이다.
메소드의 기능은 객체 외부로 공개되지 않는다. 외부에서는 메소드의 기능을 볼 수 없다. 외부로 공개된 것은 **메소드의 시그니처(signatuer)** 이다.
메소드의 시그니처는 함수의 반환형, 이름, 매개 변수 자료형을 의미한다. 인터페이스는 공개된 메소드의 시그니처이다.