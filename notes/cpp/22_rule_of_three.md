# Rule of Three

## 한 줄 정의

Rule of Three는 소멸자, 복사 생성자, 복사 대입 연산자 중 하나를 직접 정의해야 한다면 나머지 둘도 함께 생각해야 한다는 C++ 자원 관리 원칙입니다.

## 왜 필요한가

직접 힙 메모리 같은 자원을 소유하는 클래스는 자원을 언제 해제하고, 복사할 때 어떻게 처리할지 명확히 정해야 합니다.

하나만 직접 정의하고 나머지를 기본 동작에 맡기면 얕은 복사, 이중 해제, 메모리 누수 문제가 생길 수 있습니다.

## Rule of Three의 세 가지

Rule of Three는 다음 세 가지를 말합니다.

```text
1. 소멸자
2. 복사 생성자
3. 복사 대입 연산자
```

영어로는 다음과 같습니다.

```text
Destructor
Copy Constructor
Copy Assignment Operator
```

각 역할은 다음과 같습니다.

```text
소멸자
-> 자원을 어떻게 해제할 것인가

복사 생성자
-> 새 객체를 만들 때 자원을 어떻게 복사할 것인가

대입 연산자
-> 이미 있는 객체에 대입할 때 기존 자원을 어떻게 처리하고 복사할 것인가
```

## 위험한 예

```cpp
class Player
{
public:
    int* hp;

    Player()
    {
        hp = new int(100);
    }

    ~Player()
    {
        delete hp;
    }
};
```

이 클래스는 소멸자에서 힙 메모리를 직접 해제합니다.

즉 자원을 직접 소유하는 클래스입니다.

하지만 복사 생성자와 대입 연산자는 직접 정의하지 않았습니다.

그러면 C++이 만들어주는 기본 복사 생성자와 기본 대입 연산자가 사용될 수 있습니다.

이 기본 동작은 `hp` 포인터의 주소값만 복사합니다.

## 복사 생성 문제

```cpp
Player p1;
Player p2 = p1;
```

기본 복사 생성자가 주소값만 복사하면 다음과 같은 상태가 됩니다.

```text
p1.hp -> 힙 A
p2.hp -> 힙 A
```

둘이 같은 힙 메모리를 가리킵니다.

이후 둘 다 소멸될 때 같은 주소를 `delete`하려고 합니다.

```text
p1 소멸 -> 힙 A delete
p2 소멸 -> 힙 A 또 delete
```

이중 해제 문제가 생길 수 있습니다.

## 대입 문제

```cpp
Player p1;
Player p2;

p2 = p1;
```

처음에는 다음과 같을 수 있습니다.

```text
p1.hp -> 힙 A
p2.hp -> 힙 B
```

기본 대입 연산자가 주소값만 복사하면 다음처럼 됩니다.

```text
p1.hp -> 힙 A
p2.hp -> 힙 A
```

이때 원래 `p2.hp`가 가리키던 힙 B의 주소를 잃어버릴 수 있습니다.

이것은 메모리 누수입니다.

또 나중에 `p1`과 `p2`가 모두 힙 A를 해제하려고 해서 이중 해제 문제도 생길 수 있습니다.

## Rule of Three 적용 예

```cpp
class Player
{
public:
    int* hp;

    Player()
    {
        hp = new int(100);
    }

    ~Player()
    {
        delete hp;
    }

    Player(const Player& other)
    {
        hp = new int(*other.hp);
    }

    Player& operator=(const Player& other)
    {
        if (this == &other)
            return *this;

        delete hp;
        hp = new int(*other.hp);

        return *this;
    }
};
```

이 클래스는 세 가지를 모두 직접 정의합니다.

```text
~Player()
-> hp 해제

Player(const Player& other)
-> 새 객체를 만들 때 깊은 복사

operator=(const Player& other)
-> 기존 자원 해제 후 깊은 복사
```

## 현대 C++에서의 방향

Rule of Three는 반드시 이해해야 하지만, 현대 C++에서는 직접 `new/delete`를 줄이는 것이 더 좋습니다.

가능하면 값 타입, 표준 컨테이너, 스마트 포인터를 사용합니다.

```cpp
class Player
{
private:
    int hp;
};
```

또는:

```cpp
class Player
{
private:
    std::unique_ptr<int> hp;
};
```

실무 감각은 다음과 같습니다.

```text
직접 new/delete를 쓰면 Rule of Three를 생각해야 함
가능하면 값 타입, 컨테이너, 스마트 포인터를 사용해 직접 자원 관리를 줄임
```

## 게임 개발 연결

게임 객체는 다음과 같은 자원을 들고 있을 수 있습니다.

```text
동적 배열
인벤토리 아이템 목록
버프 목록
스킬 상태
직접 할당한 리소스 핸들
```

이런 자원을 직접 관리한다면 다음을 고민해야 합니다.

```text
소멸할 때 어떻게 정리할지
복사할 때 공유할지 깊은 복사할지
대입할 때 기존 자원을 어떻게 처리할지
```

고민 없이 기본 복사에 맡기면 메모리 누수, 이중 해제, 해제된 리소스 접근 같은 문제가 생길 수 있습니다.

## 면접 답변

Rule of Three는 소멸자, 복사 생성자, 복사 대입 연산자 중 하나를 직접 정의해야 하는 클래스라면 나머지 둘도 함께 정의해야 할 가능성이 높다는 C++ 자원 관리 원칙입니다. 직접 힙 메모리 같은 자원을 소유하는 클래스는 소멸 시 자원 해제뿐 아니라 복사 생성과 대입 시에도 깊은 복사나 기존 자원 정리가 필요하기 때문입니다.

## 확인 질문

- Rule of Three의 세 가지 함수는 무엇일까?
- 소멸자만 직접 정의한 클래스가 위험할 수 있는 이유는 무엇일까?
- 복사 생성자와 대입 연산자를 직접 정의해야 하는 경우는 언제일까?
- 현대 C++에서는 직접 `new/delete` 대신 무엇을 사용하는 것이 좋을까?

