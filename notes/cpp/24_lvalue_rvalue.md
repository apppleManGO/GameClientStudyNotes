# Lvalue와 Rvalue (좌값과 우값)

## 한 줄 정의

Lvalue와 Rvalue는 C++ 표현식의 값 범주(Value Category)로, 표현식이 객체나 함수의 정체성을 나타내는지, 값을 계산하거나 자원을 재사용할 수 있는 대상으로 나타내는지 구분하는 개념입니다.

## 왜 필요한가

이전에 공부한 Rule of Five에서 복사 생성자는 `const Player&`, 이동 생성자는 `Player&&`를 사용했습니다.

원본 데이터를 유지해야 할 때는 복사하고, 기존 자원을 재사용해도 될 때는 이동을 고려합니다. 컴파일러는 표현식의 타입과 값 범주를 이용해 적합한 오버로드를 선택합니다.

예를 들어 큰 인벤토리 배열을 복사하면 원소 복사와 메모리 할당 비용이 발생할 수 있지만, 이동하면 기존 버퍼의 소유권을 넘겨받아 비용을 줄일 수 있습니다.

## 핵심 설명

### 1. Lvalue

Lvalue는 객체나 함수의 정체성을 나타내는 기본 값 범주입니다. 보통 이름을 통해 반복 접근할 수 있지만, 이름이 있어야만 하는 것은 아닙니다.

```cpp
int hp = 100;
int* ptr = &hp;
int arr[3] = {10, 20, 30};

hp = 80;
*ptr = 50;
arr[0] = 20;
```

`hp`, `*ptr`, `arr[0]`은 모두 lvalue입니다.

대입 연산자의 왼쪽에 있어야 하거나 수정 가능해야 한다는 뜻은 아닙니다.

```cpp
int a = 10;
int b = 20;
a = b; // 오른쪽의 b도 lvalue

const int MaxHP = 100; // MaxHP도 lvalue
// MaxHP = 200; // const이므로 오류
```

### 2. Rvalue와 현대 C++의 값 범주

Rvalue에는 계산된 값이나 임시 객체를 초기화하는 표현식뿐 아니라 기존 객체를 이동 대상으로 나타내는 표현식도 포함됩니다.

| 기본 범주 | 의미 | 예시 |
| --- | --- | --- |
| lvalue | 일반적으로 지속되는 정체성을 나타내는 표현식 | `hp`, `*ptr` |
| prvalue | 값을 계산하거나 객체를 초기화하는 표현식 | `100`, `hp + 10`, `Player{}` |
| xvalue | 정체성이 있으며 자원을 재사용할 수 있는 대상으로 나타내는 표현식 | `std::move(player)` |

```text
glvalue = lvalue + xvalue
rvalue  = prvalue + xvalue
```

rvalue라고 해서 반드시 메모리에 존재하지 않는 것은 아닙니다. 임시 객체도 실체화되면 수명이 있고, 생성자와 소멸자가 호출될 수 있습니다.

### 3. Lvalue Reference와 Rvalue Reference

```cpp
#include <utility>

int hp = 100;

int& a = hp;                 // lvalue 참조
const int& b = 100;          // const lvalue 참조
int&& c = hp + 10;           // rvalue 참조
int&& d = std::move(hp);     // 기존 객체를 이동 대상으로 참조

// int& e = 100;             // 오류
// int&& f = hp;             // 오류
```

동일한 타입의 일반적인 참조 바인딩을 기준으로 비교하면 다음과 같습니다.

| 참조 타입 | lvalue | rvalue |
| --- | --- | --- |
| `T&` (non-const) | 가능 | 불가능 |
| `const T&` | 가능 | 가능 |
| `T&&` (non-const, 비추론 문맥) | 불가능 | 가능 |

지역 참조자를 임시 객체에 직접 바인딩하면 일정한 조건에서 임시 객체의 수명이 참조자의 수명까지 연장됩니다. 함수 매개변수나 반환 참조 등 모든 상황에서 수명이 연장되는 것은 아닙니다.

### 4. 이름이 있는 rvalue reference 변수

```cpp
int&& ref = 100;

int& a = ref;            // 가능
// int&& b = ref;        // 오류
int&& c = std::move(ref); // 가능
```

ref의 선언 타입은 int&&이지만, 이름 ref를 사용한 표현식은 lvalue입니다.

참조 타입과 표현식의 값 범주는 서로 다른 개념입니다.

이동 생성자의 매개변수 other도 이름으로 접근하면 lvalue입니다. 따라서 멤버 자원을 이동하려면 다음과 같이 명시할 수 있습니다.

```cpp
Player(Player&& other) noexcept
    : items(std::move(other.items))
{
}
```

### 5. std::move의 역할

std::move는 자원을 직접 이동하지 않습니다. 객체 표현식을 rvalue reference로 캐스팅하여 이동 가능한 대상으로 나타냅니다.

```text
player (lvalue)
 -> std::move(player) (xvalue)
 -> 이동 생성자 또는 이동 대입 연산자 선택 가능
 -> 선택된 함수에서 실제 자원 이동
```

이동 연산이 없거나 const 객체처럼 이동 오버로드에 바인딩할 수 없는 경우에는 복사가 발생하거나 컴파일 오류가 날 수 있습니다.

이동된 표준 라이브러리 객체는 별도의 보장이 없다면 유효하지만 구체적인 값은 보장되지 않는 상태(valid but unspecified state)입니다. 이동 후 항상 비어 있다고 가정하면 안 됩니다.

## C++ 예제

```cpp
#include <iostream>
#include <utility>

class Player
{
public:
    Player() = default;

    Player(const Player& other)
    {
        std::cout << "Copy Constructor\n";
    }

    Player(Player&& other) noexcept
    {
        std::cout << "Move Constructor\n";
    }
};

int main()
{
    Player p1;
    Player p2 = p1;
    Player p3 = std::move(p1);
}
```

예상 출력:

```text
Copy Constructor
Move Constructor
```

p1은 lvalue이므로 복사 생성자를 선택하고, std::move(p1)은 xvalue이므로 이 예제에서는 이동 생성자를 선택합니다. 위 예제는 호출되는 생성자를 관찰하기 위한 것으로 실제 자원 이전을 구현한 것은 아닙니다.

C++17부터 같은 타입의 prvalue로 객체를 초기화하는 경우에는 복사나 이동 생성자가 호출되지 않고 직접 초기화되는 경우도 있습니다. 이는 이후 복사 생략에서 공부할 내용입니다.

## Unity / Unreal 연결

### 인벤토리 데이터 (C++)

```cpp
#include <vector>
#include <utility>

struct Item
{
    int id;
};

class Inventory
{
private:
    std::vector<Item> items;

public:
    void SetItems(const std::vector<Item>& newItems)
    {
        items = newItems;
    }

    void SetItems(std::vector<Item>&& newItems)
    {
        items = std::move(newItems);
    }
};
```

```cpp
Inventory inventory;
std::vector<Item> rewardItems = {{1}, {2}};

inventory.SetItems(rewardItems);            // 복사
inventory.SetItems(std::move(rewardItems)); // 이동
```

기존 보상 목록을 유지할 필요가 있으면 복사하고, 소유권을 넘겨도 된다면 이동을 고려할 수 있습니다. 배열, 스폰 목록, 던전 데이터, 로딩 데이터 등에도 적용할 수 있습니다.

### Unreal Engine

언리얼에서는 std::move와 개념적으로 유사한 MoveTemp를 사용할 수 있습니다.

```cpp
TArray<FItemData> RewardItems;

TArray<FItemData> InventoryA = RewardItems;           // 복사
TArray<FItemData> InventoryB = MoveTemp(RewardItems); // 이동
```

| 표준 C++ | Unreal Engine의 유사 기능 |
| --- | --- |
| std::vector | TArray |
| std::string | FString |
| std::unique_ptr | TUniquePtr |
| std::move | MoveTemp |

각 타입과 함수의 세부 구현이나 사용 제약은 서로 다를 수 있습니다.

### Unity C#

```csharp
Player p1 = new Player();
Player p2 = p1;
```

C#에서 Player가 class라면 p2에는 객체 자체가 아니라 참조가 복사됩니다. p1과 p2는 같은 객체를 참조합니다.

반면 C++의 값 객체 초기화는 타입에 따라 복사나 이동이 발생할 수 있습니다. C#의 참조 대입을 C++의 이동 의미론과 동일하게 생각하면 안 됩니다.

## 요약

- 값 범주는 변수의 선언 타입이나 대입문의 좌우 위치가 아닌 표현식의 성질입니다.
- lvalue와 xvalue는 정체성을 나타내고, prvalue와 xvalue는 rvalue에 속합니다.
- 일반적인 non-const T&는 lvalue에, T&&는 rvalue에 바인딩됩니다.
- 이름이 있는 rvalue reference 변수도 그 이름을 사용한 표현식은 lvalue입니다.
- std::move는 캐스팅이며, 실제 이동은 선택된 이동 연산에서 수행됩니다.

## 면접 답변

**Lvalue와 Rvalue의 차이는 무엇인가요?**

Lvalue는 객체나 함수의 정체성을 나타내는 기본 값 범주이고, Rvalue는 값을 계산하거나 자원을 재사용할 수 있는 대상으로 나타내는 표현식입니다. C++11부터 Rvalue Reference가 도입되어 복사와 이동을 구분할 수 있게 되었고, 이를 통해 불필요한 메모리 할당과 복사를 줄일 수 있습니다.

**std::move는 무엇인가요?**

std::move는 직접 자원을 이동하는 것이 아니라 객체를 rvalue로 취급할 수 있도록 캐스팅하는 함수입니다. 실제 자원 이동은 선택된 이동 생성자 또는 이동 대입 연산자에서 수행됩니다.

## 확인 질문 (선택 복습)

- 대입 연산자의 오른쪽에 있는 변수도 lvalue일 수 있는 이유는 무엇일까?
- const lvalue reference와 rvalue reference의 차이는 무엇일까?
- Player&& other에서 other 표현식은 왜 lvalue일까?
- std::move만 호출하면 실제로 자원이 이동할까?

## 다음 학습

이동 의미론과 std::move: 이동 생성자, 이동 대입 연산자, 이동 후 객체의 상태, noexcept와 컨테이너 재배치를 연결해서 공부합니다.

## 참고 자료

- [이전 학습: Rule of Five](23_rule_of_five.md)
- [cppreference - Value categories](https://en.cppreference.com/w/cpp/language/value_category)
- [cppreference - std::move](https://en.cppreference.com/w/cpp/utility/move)
