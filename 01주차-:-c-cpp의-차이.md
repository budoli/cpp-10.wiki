
구분 | C | C++
-- | -- | --
객체 지향 지원 | 없음 | 클래스, 객체, 상속, 다형성, 캡슐화 지원
네임스페이스 | 지원하지 않음 | 네임스페이스(namespace) 제공으로 이름 충돌 방지
입출력 방식 | printf, scanf 함수 사용 | cin, cout과 같은 입출력 스트림 사용
함수 오버로딩 | 지원하지 않음 | 함수 오버로딩 지원
연산자 오버로딩 | 지원하지 않음 | 연산자 오버로딩 지원
예외 처리 | 없음 | try-catch 예외 처리 지원
표준 라이브러리 | 제한적 표준 라이브러리 제공 | STL(표준 템플릿 라이브러리)을 제공
메모리 관리 | malloc(), free() | new, delete 키워드로 동적 메모리 관리
접근 제어 | 접근 제어 키워드 없음 | public, private, protected 등 접근 제어자 제공
상수 표현식 | #define을 주로 사용 | const, constexpr 등을 제공하여 상수 표현
구조체(struct) | 데이터만 포함 가능 | 데이터 및 멤버 함수 포함 가능
문법의 엄격성 | 비교적 단순하고 유연 | 복잡하고 엄격한 문법
지역변수 선언 | 함수의 맨 처음에서만 가능 | 코드 중간에도 선언 가능

# C와 C++의 핵심 특징 비교

## 1. 클래스와 객체 지향 프로그래밍 지원 여부

- **C 언어**
    - 객체 지향 개념 없음
    - 구조체(`struct`)에 데이터만 저장 가능하며, 관련된 함수는 따로 정의해야 함

```c
#include <stdio.h>

struct Person {
    char name[20];
    int age;
};

void printPerson(struct Person p) {
    printf("이름: %s, 나이: %d\n", p.name, p.age);
}

int main() {
    struct Person p = {"홍길동", 30};
    printPerson(p);
    return 0;
}
```

- **C++ 언어**
    - 클래스(Class)를 통해 데이터와 함수를 하나로 관리
    - 캡슐화(접근 제어)를 통해 데이터 보호 가능

```cpp
#include <iostream>
#include <string>
using namespace std;

class Person {
private:
    string name;
    int age;

public:
    Person(string n, int a) : name(n), age(a) {}

    void printPerson() {
        cout << "이름: " << name << ", 나이: " << age << endl;
    }
};

int main() {
    Person p("홍길동", 30);
    p.printPerson();
    return 0;

```

---

## 2. 함수 오버로딩(Function Overloading)

- **C 언어**
    - 이름이 같은 함수를 만들 수 없어 타입마다 별도의 함수명을 써야 함

```c
#include <stdio.h>

int addInt(int a, int b) {
    return a + b;
}

double addDouble(double a, double b) {
    return a + b;
}

int main() {
    printf("정수 합: %d\n", addInt(3, 5));
    printf("실수 합: %.2f\n", addInt(3.2, 5.4)); // 부정확한 사용 예시
    return 0;
}
```

- **C++ 언어**
    - 같은 함수 이름을 여러 번 사용 가능하며, 매개변수의 개수 또는 타입으로 구분

```cpp
#include <iostream>
using namespace std;

int add(int a, int b) {
    return a + b;
}

double add(double a, double b) {
    return a + b;
}

int main() {
    cout << "정수 덧셈: " << add(3, 5) << endl;      // int 타입 호출
    cout << "실수 덧셈: " << add(3.2, 5.4) << endl;  // double형 호출
    return 0;
}
```

---

## 3. 예외 처리(Exception Handling)

- **C 언어**
    - 예외 처리 문법이 없어서 if문과 리턴값으로 에러 처리

```c
#include <stdio.h>

int divide(int a, int b) {
    if (b == 0) {
        printf("0으로 나눌 수 없음\n");
        return -1; // 명시적인 에러 처리
    }
    return a / b;
}

int main() {
    int result = divide(10, 0);
    if(result != -1) {
        printf("결과: %d\n", result);
    }
    return 0;
}
```

- **C++ 언어**
    - `try-catch` 구문으로 명확한 예외 처리 가능

```cpp
#include <iostream>
using namespace std;

double divide(int a, int b) {
    if(b == 0) throw "0으로 나눌 수 없음"; // 예외 발생
    return static_cast<double>(a) / b;
}

int main() {
    try {
        double result = divide(10, 0);
        cout << "결과: " << result << endl;
    } catch (const char* e) {
        cout << "예외 발생: " << e << endl;
    }
    return 0;
}
```

## 📌 C와 C++의 차이점 요약
C++은 C의 장점을 유지하면서 객체지향적 설계, 풍부한 라이브러리, 고급 기능 등을 제공하여 보다 다양하고 효율적인 프로그램 개발이 가능함.

