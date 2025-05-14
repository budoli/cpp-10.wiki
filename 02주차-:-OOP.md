# 객체지향 프로그래밍

객체지향 프로그래밍(OOP)은 **확장성과 재사용성이 뛰어난** 프로그램을 만들기 위한 패러다임입니다. 객체지향 프로그래밍은 사고방식이며 방법론이기 때문에, 객체지향 언어를 사용하지 않더라도 객체지향 프로그래밍을 할 수 있습니다. 하지만, 객체지향 언어를 사용하면 이를 더 쉽게 구현할 수 있습니다.

- 객체지향은 단순한 프로그래밍 방식이 아니라, 여러 **특성**과 **기법**을 포함한 프로그래밍 패러다임입니다.
- 비객체지향 언어로도 객체지향 프로그래밍을 만들 수 있지만, 대부분의 경우 객체지향 언어가 더 효과적입니다.
  
**객체지향의 주요 개념:**
- **Object (객체)**
- **Class (클래스)**
- **Instance (인스턴스)**
- **Abstraction (추상화)**
- **Inheritance (상속)**
- **Encapsulation (캡슐화)**
- **Polymorphism (다형성)**
- **Message (메시지)**
- **Interface (인터페이스)**

---

### 1. **Object (객체)**

![image](https://github.com/user-attachments/assets/ac10a467-3970-4179-be0a-1e01a9df13d3)

객체지향에서 객체는 **상태와 행동**의 묶음입니다. 객체는 **상태(속성)** 와 **행동(메소드)** 을 가집니다. 객체는 독립적으로 존재하며 다른 객체와 구별됩니다.

- **상태**: 변수 또는 속성, 객체가 가지고 있는 정보
- **행동**: 메소드 또는 함수, 객체가 수행할 수 있는 동작

객체는 현실 세계의 물리적 객체뿐만 아니라 개념적 객체도 표현할 수 있습니다.

---

### 2. **Class (클래스)**

클래스는 객체들의 **공통된 특성**을 정의하는 **템플릿(틀)** 입니다. 클래스는 객체의 **상태와 행동을 정의** 하며, 객체는 클래스의 **인스턴스** 입니다.

- 클래스는 객체의 **속성과 메소드**를 정의합니다.
- 객체는 클래스로부터 생성된 **실체**입니다.

```csharp
class Car {
    public string brand;
    public int speed;
    
    public void SpeedUp() {
        speed += 10;
    }
    
    public void SpeedDown() {
        speed -= 10;
    }
}
```

---

### 3. **Abstraction (추상화)**


![abstraction1](https://github.com/user-attachments/assets/9c400095-348b-4bf7-b7a3-9f096a3db370)
> https://medium.com/lets-do-it-pl/what-is-abstraction-what-are-the-differences-between-abstract-classes-and-interfaces-383dc9347282

추상화는 객체의 **핵심적인 기능과 특성만을 강조**하고 불필요한 세부 사항을 숨기는 과정입니다.

- 프로그램에서 추상화된 형식은 **Abstract Data Type (ADT)** 또는 **User Defined Type (UDT)** 으로 표현됩니다.
- 추상화는 복잡한 시스템을 간소화하고, 필수적인 정보만을 사용자에게 제공하여 이해도를 높입니다.

---

### 4. **Inheritance (상속)**

상속은 **하위 클래스**가 **상위 클래스**의 속성과 메소드를 물려받는 기법입니다. 상속을 사용하면 **코드 재사용** 이 가능하며, 상위 클래스의 기능을 하위 클래스에서 확장할 수 있습니다.

상속의 주요 개념:
- **상위 클래스 (Super Class)**: 부모 클래스
- **하위 클래스 (Sub Class)**: 자식 클래스

**상속 예시:**

```csharp
// 상위 클래스 (부모 클래스)
class Person {
    public string name;
    public int age;
    
    public void Speak() {
        Console.WriteLine("Hello");
    }
}

// 하위 클래스 (자식 클래스)
class Teacher : Person {
    public string subject;
    
    public void Teach() {
        Console.WriteLine("Teaching " + subject);
    }
}

class Student : Person {
    public int grade;
    
    public void Study() {
        Console.WriteLine("Studying");
    }
}
```

여기서 `Teacher`와 `Student`는 `Person` 클래스를 상속받아, `Speak` 메소드와 `name`, `age`와 같은 속성을 공유합니다. 각 하위 클래스는 자신만의 추가적인 기능을 가질 수 있습니다.

---

### 5. **Encapsulation (캡슐화)**

캡슐화는 객체의 **속성과 행동을 하나의 단위로 묶는 것**입니다. 또한 **정보 은닉**을 통해 외부에서 객체의 내부 구현을 알지 못하도록 숨깁니다.

- **정보 은닉**: 객체의 세부 구현은 감추고, 필요한 메소드만 외부에 공개하여 객체를 **사용하는 사람**이 세부 구현을 몰라도 되게 만듭니다.
- 이를 통해 객체는 **자신의 데이터를 보호**하며, 내부 상태를 변경할 수 있는 방법을 외부에 제공하여 안전성을 보장합니다.

---

### 6. **Polymorphism (다형성)**

다형성은 **같은 메시지**에 대해 **다양한 방식**으로 반응할 수 있는 능력을 의미합니다.

- **오버라이딩**: 자식 클래스에서 부모 클래스의 메소드를 재정의하여 다르게 동작하게 하는 방법
- **오버로딩**: 같은 이름의 메소드를 인수에 따라 다르게 정의하여 사용하는 방법

**다형성 예시:**

```csharp
class Animal {
    public virtual void MakeSound() {
        Console.WriteLine("Animal makes sound");
    }
}

class Dog : Animal {
    public override void MakeSound() {
        Console.WriteLine("Bark");
    }
}

class Cat : Animal {
    public override void MakeSound() {
        Console.WriteLine("Meow");
    }
}

class Program {
    static void Main() {
        Animal myAnimal = new Animal();
        Animal myDog = new Dog();
        Animal myCat = new Cat();
        
        myAnimal.MakeSound();  // Animal makes sound
        myDog.MakeSound();     // Bark
        myCat.MakeSound();     // Meow
    }
}
```

---

### 7. **Message (메시지)**

객체는 **메시지를 통해** 서로 상호작용하며, 메시지는 객체에게 **메소드를 호출하는** 방법으로 사용됩니다. 객체는 메시지를 받으면 적절한 메소드를 실행합니다.

**메시지 예시:**

```csharp
class Car {
    public int speed;
    
    public void SpeedUp() {
        speed += 10;
    }
    
    public void SpeedDown() {
        speed -= 10;
    }
}

class Person {
    Car myCar = new Car();
    
    public void Drive() {
        myCar.SpeedUp();  // 메시지를 통해 Car 객체의 메소드 호출
    }
}
```

---

### 8. **Interface (인터페이스)**

인터페이스는 객체의 **외부와 내부**를 **구분**하는 역할을 합니다. 인터페이스는 메소드 시그니처만 정의하고, 그 실제 구현은 클래스에서 합니다. 인터페이스를 사용하면 객체 간의 상호작용을 정의하는 **계약**을 설정할 수 있습니다.

- 인터페이스는 메소드의 **시그니처만 제공**하고, 실제 구현은 **클래스에서** 담당합니다.
- 객체가 구현해야 할 **메소드들의 규격**을 정의하는 중요한 역할을 합니다.

**인터페이스 예시:**

```csharp
interface IDriveable {
    void Drive();
}

class Car : IDriveable {
    public void Drive() {
        Console.WriteLine("Driving the car");
    }
}

class Bike : IDriveable {
    public void Drive() {
        Console.WriteLine("Riding the bike");
    }
}

class Program {
    static void Main() {
        IDriveable myCar = new Car();
        myCar.Drive();  // Driving the car

        IDriveable myBike = new Bike();
        myBike.Drive(); // Riding the bike
    }
}
```

---

### 결론

객체지향 프로그래밍은 **재사용성과 확장성을 제공**하는 강력한 패러다임입니다. 이를 통해 **복잡한 시스템을 보다 쉽게 관리하고 설계**할 수 있으며, 각 객체가 독립적으로 작업을 처리하도록 하여 시스템의 유지보수를 용이하게 만듭니다.