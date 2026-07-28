# Rule of Five

## 한 줄 정의

Rule of Five는 Rule of Three에 이동 생성자와 이동 대입 연산자까지 더한 현대 C++ 자원 관리 원칙입니다.

## 왜 필요한가

C++11 이후에는 복사뿐 아니라 이동 개념이 중요해졌습니다.

복사는 새 메모리를 만들고 값을 복사하는 방식입니다.

```text
p1.hp -> 힙 A
p2.hp -> 새 힙 B에 값 복사
```

반면 이동은 원본이 가진 자원의 소유권을 새 객체에게 넘기는 방식입니다.

```text
복사 = 값을 새로 복제
이동 = 자원 소유권을 넘김
```

원본 객체를 더 이상 사용할 필요가 없거나 임시 객체를 다룰 때, 이동은 불필요한 깊은 복사를 줄여 성능에 도움이 될 수 있습니다.

## Rule of Three 복습

Rule of Three는 다음 세 가지입니다.

```text
1. 소멸자
2. 복사 생성자
3. 복사 대입 연산자
```

이 셋은 복사 중심의 자원 관리와 관련이 있습니다.

## Rule of Five의 다섯 가지

Rule of Five는 다음 다섯 가지입니다.

```text
1. 소멸자
2. 복사 생성자
3. 복사 대입 연산자
4. 이동 생성자
5. 이동 대입 연산자
```

영어로는 다음과 같습니다.

```text
Destructor
Copy Constructor
Copy Assignment Operator
Move Constructor
Move Assignment Operator
```

원칙은 다음과 같습니다.

```text
자원을 직접 소유하는 클래스를 만들었다면
복사뿐 아니라 이동 시 자원 소유권을 어떻게 넘길지도 생각해야 한다.
```

## 이동 생성자

이동 생성자는 다음 형태입니다.

```cpp
Player(Player&& other)
{
    hp = other.hp;
    other.hp = nullptr;
}
```

`Player&&`는 이동 가능한 객체를 받는다고 이해하면 됩니다.

핵심은 다음 부분입니다.

```cpp
hp = other.hp;
other.hp = nullptr;
```

```text
other가 가진 힙 메모리 주소를 가져온다.
other는 더 이상 그 메모리를 소유하지 않게 nullptr로 만든다.
```

이동 전:

```text
other.hp -> 힙 A
this.hp  -> 없음
```

이동 후:

```text
this.hp  -> 힙 A
other.hp -> nullptr
```

새 메모리를 만들고 값을 복사하는 것이 아니라, 기존 자원의 소유권을 넘겨받는 것입니다.

## 왜 nullptr로 만들까?

이동 생성자에서 `other.hp = nullptr;`를 하는 이유는 자원의 소유권을 현재 객체로 이전한 뒤, 원본 객체가 같은 메모리를 다시 해제하지 않도록 하기 위해서입니다.

만약 `other.hp = nullptr;`를 하지 않으면 다음 상태가 됩니다.

```text
this.hp  -> 힙 A
other.hp -> 힙 A
```

둘 다 같은 메모리를 가리키게 됩니다.

그러면 나중에 둘 다 소멸될 때 같은 메모리를 `delete`할 수 있습니다.

```text
this 소멸 -> 힙 A delete
other 소멸 -> 힙 A 또 delete
```

이중 해제 문제가 생길 수 있습니다.

따라서 이동 후에는 원본 객체를 안전한 상태로 만들어야 합니다.

```text
this.hp  -> 힙 A
other.hp -> nullptr
```

`delete nullptr;`은 안전합니다.

## 이동 대입 연산자

이동 대입 연산자는 이미 존재하는 객체에 다른 객체의 자원을 넘겨받을 때 사용합니다.

```cpp
Player& operator=(Player&& other)
{
    if (this == &other)
        return *this;

    delete hp;

    hp = other.hp;
    other.hp = nullptr;

    return *this;
}
```

흐름은 다음과 같습니다.

```text
1. 자기 자신 대입 체크
2. 내가 원래 갖고 있던 자원 해제
3. other의 자원 주소를 가져옴
4. other는 nullptr로 비움
5. *this 반환
```

## Rule of Five 전체 예시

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

    Player(Player&& other) noexcept
    {
        hp = other.hp;
        other.hp = nullptr;
    }

    Player& operator=(Player&& other) noexcept
    {
        if (this == &other)
            return *this;

        delete hp;

        hp = other.hp;
        other.hp = nullptr;

        return *this;
    }
};
```

`noexcept`는 이 함수가 예외를 던지지 않는다는 뜻입니다.

이동 생성자와 이동 대입 연산자에 자주 붙습니다.

## Rule of Zero

Rule of Five를 이해하는 것은 중요하지만, 현대 C++에서는 가능하면 직접 다섯 개를 구현하지 않는 방향이 좋습니다.

이것을 Rule of Zero라고 합니다.

```text
직접 소멸자, 복사 생성자, 대입 연산자, 이동 생성자, 이동 대입 연산자를 만들지 않도록 설계하자.
```

방법은 자원 관리를 안전한 타입에 맡기는 것입니다.

```cpp
class Player
{
private:
    int hp;
    std::vector<Item> items;
    std::unique_ptr<Weapon> weapon;
};
```

값 타입, 표준 컨테이너, 스마트 포인터를 사용하면 직접 자원을 관리할 일이 줄어듭니다.

## 게임 개발 연결

게임 개발에서 이동은 성능과 연결됩니다.

```text
큰 배열
인벤토리 데이터
임시 객체
리소스 핸들
컨테이너 내부 재배치
```

이런 데이터를 매번 깊은 복사하면 비용이 큽니다.

이동은 새로 복사하지 않고 자원 소유권을 넘기는 방식이므로 더 효율적일 수 있습니다.

```text
큰 아이템 목록을 복사
-> 비용 큼

큰 아이템 목록의 소유권을 이동
-> 훨씬 가벼움
```

## 면접 답변

Rule of Five는 Rule of Three의 소멸자, 복사 생성자, 복사 대입 연산자에 이동 생성자와 이동 대입 연산자를 더한 현대 C++ 자원 관리 원칙입니다. 자원을 직접 소유하는 클래스라면 복사뿐 아니라 이동 시 자원 소유권을 어떻게 넘길지도 정의해야 합니다. 이동은 새 메모리를 복사하는 대신 원본 객체가 가진 자원의 소유권을 넘기고, 원본은 `nullptr` 같은 안전한 상태로 만드는 방식입니다. 다만 현대 C++에서는 가능하면 값 타입, 컨테이너, 스마트 포인터를 사용해 직접 정의할 필요가 없게 만드는 Rule of Zero도 중요합니다.

## 확인 질문

- Rule of Five의 다섯 가지 함수는 무엇일까?
- 이동 생성자는 복사 생성자와 어떻게 다를까?
- 이동 생성자에서 원본 포인터를 `nullptr`로 만드는 이유는 무엇일까?
- Rule of Zero는 왜 중요할까?

