# 이동 의미론 (Move Semantics)과 std::move

## 한 줄 정의

이동 의미론은 기존 객체의 자원을 복제하는 대신 재사용하거나 소유권을 이전하여 불필요한 복사 및 메모리 할당 비용을 줄이는 C++11의 기능입니다.

## 왜 필요한가

100MB의 힙 데이터를 소유하는 객체 A를 객체 B로 전달한다고 가정합니다.

```text
깊은 복사:
A -> 기존 메모리 100MB
B -> 새로운 메모리 100MB
총 데이터 메모리 200MB

이동 (버퍼 소유권 이전 방식):
A -> nullptr
B -> 기존 메모리 100MB
총 데이터 메모리 100MB
```

기존 메모리의 주소를 넘겨받고 원본의 소유권을 제거하면 새 메모리 할당과 데이터 복제를 피할 수 있습니다. 위 수치는 객체 자체와 관리 정보의 크기를 제외한 설명용 예시입니다.

- 얕은 복사: 주소 복사
- 깊은 복사: 자원 복제
- 이동: 자원 소유권 이전

단순히 주소를 복사하는 것만으로는 이동이 아닙니다. 자원을 소유하던 원본을 안전한 상태로 만들어 이중 해제를 방지하는 것이 핵심입니다. 모든 타입의 이동이 주소 이전으로 구현되는 것은 아닙니다.

## 핵심 설명

### 1. 이동 생성자와 이동 대입 연산자

이동 생성자는 새 객체에 자원을 이전하고, 이동 대입 연산자는 이미 존재하는 객체에 자원을 이전합니다.

| 구분 | 이동 생성자 | 이동 대입 연산자 |
| --- | --- | --- |
| 형태 | `T(T&& other)` | `T& operator=(T&& other)` |
| 대상 | 새로운 객체 | 기존 객체 |
| 기존 자원 처리 | 이전 자원 없음 | 기존 자원 처리 필요 |
| 반환 타입 | 없음 | 일반적으로 T& |

이동 대입 시 기존 메모리를 해제하지 않고 주소만 덮어쓰면 메모리 누수가 생길 수 있습니다. 자기 자신에 대한 이동 대입도 고려해야 합니다.

### 2. std::move

std::move는 직접 데이터를 이동하지 않고 표현식을 이동 대상으로 취급할 수 있도록 rvalue reference로 캐스팅합니다. 일반 객체에 대해 그 결과 표현식은 xvalue입니다.

```cpp
std::move(a);                  // 캐스팅만 수행, 실제 자원 이전 없음
Buffer b = std::move(a);       // 이동 생성자 선택 가능
b = std::move(c);              // 이동 대입 연산자 선택 가능
```

```text
lvalue -> std::move -> xvalue -> 적합한 오버로드 선택 -> 실제 이동 연산
```

이동 생성자 매개변수 `T&& other`에서 이름 other를 사용한 표현식은 lvalue입니다. 따라서 클래스 타입의 멤버를 이동시키려면 필요에 따라 `std::move(other.member)`를 사용합니다.

std::move를 호출한다고 항상 이동하는 것은 아닙니다. 이동 연산을 사용할 수 없으면 복사가 선택되거나 컴파일 오류가 발생할 수 있습니다.

### 3. 이동 이후의 객체

이동 후 원본 객체의 수명은 끝나지 않습니다. 표준 라이브러리 객체는 별도 보장이 없다면 유효하지만 구체적인 값은 보장되지 않는 상태(valid but unspecified state)입니다.

```cpp
std::vector<int> a = {10, 20, 30};
std::vector<int> b = std::move(a);

a.clear();         // 가능
a.push_back(10);   // 가능
a = {1, 2, 3};     // 가능
```

이동 직후 원본이 반드시 비어 있다고 일반화하거나 이전 원소가 남아 있다고 가정하면 안 됩니다. 원소 접근 등의 연산은 전제 조건을 충족해야 합니다. unique_ptr처럼 이동 후 상태가 별도로 보장되는 타입도 있습니다.

### 4. const 객체의 이동

```cpp
const std::vector<int> a = {1, 2, 3};
std::vector<int> b = std::move(a); // 복사 생성
```

std::move는 const를 제거하지 않습니다. 위 표현식은 const std::vector<int>&&로 캐스팅되므로 일반적인 non-const 이동 생성자에 바인딩할 수 없고 복사 생성자가 선택됩니다.

### 5. noexcept와 vector 재할당

noexcept는 예외가 함수 밖으로 전파되지 않는다는 선언입니다. 예외가 발생해 함수 밖으로 빠져나가려고 하면 std::terminate가 호출됩니다.

vector는 capacity가 부족하면 새로운 저장 공간을 할당하고 기존 원소들을 재배치합니다. 이 과정에서 일부 원소의 이동이 끝난 후 예외가 발생하면 원본 상태를 복구하기 어려울 수 있습니다.

| 원소 타입의 조건 | 일반적인 vector 재배치 방식 |
| --- | --- |
| 이동 생성자가 noexcept | 이동 |
| 이동 중 예외 발생 가능, 복사 가능 | 복사 가능 |
| 복사 불가능 | 이동 사용 가능 (예외 안전성 보장이 약해질 수 있음) |

실제로 예외가 전파되지 않는 이동 연산에는 noexcept를 선언하는 것이 좋습니다.

일반적인 std::vector의 이동 생성은 버퍼 소유권을 이전하여 O(1)에 가능하지만, 복사 생성은 원소 수에 비례하는 O(N)입니다. 할당자가 다른 경우의 이동이나 고정 크기 배열처럼 원소를 직접 소유하는 타입은 원소별 이동이 필요할 수 있으므로 모든 이동이 O(1)인 것은 아닙니다.

### 6. Rule of Zero

자원을 직접 관리하는 대신 vector, unique_ptr 등 RAII 타입에 관리를 맡기면 특수 멤버 함수를 직접 구현할 필요가 줄어듭니다.

```cpp
class Player
{
    int hp = 100;
    std::vector<Item> items;
    std::unique_ptr<Weapon> weapon;
};
```

이 예제는 멤버 타입이 이동 가능하고 별도의 특수 멤버 함수를 선언하지 않았다는 가정에서 멤버별 이동이 가능합니다. unique_ptr 때문에 기본 복사 연산은 삭제됩니다.

## C++ 예제

다음은 힙 배열의 소유권을 직접 이전하는 이동 전용 클래스입니다. 학습용 예시이며 실무에서는 가능하면 vector나 unique_ptr를 사용하는 것이 좋습니다.

```cpp
#include <utility>

class Buffer
{
private:
    int* data;

public:
    Buffer() : data(new int[1000]{}) {}

    ~Buffer()
    {
        delete[] data;
    }

    Buffer(const Buffer&) = delete;
    Buffer& operator=(const Buffer&) = delete;

    Buffer(Buffer&& other) noexcept
        : data(other.data)
    {
        other.data = nullptr;
    }

    Buffer& operator=(Buffer&& other) noexcept
    {
        if (this == &other)
            return *this;

        delete[] data;
        data = other.data;
        other.data = nullptr;

        return *this;
    }
};

int main()
{
    Buffer a;
    Buffer b = std::move(a); // 이동 생성
    Buffer c;
    c = std::move(b);        // 이동 대입
}
```

이동 생성은 원본이 보유한 주소를 넘겨받고 원본 포인터를 nullptr로 변경합니다. 이동 대입은 추가로 기존 자원을 해제합니다. delete[] nullptr은 안전하므로 이동된 원본 객체도 정상적으로 소멸할 수 있습니다.

## Unity / Unreal 연결

### 던전 생성 데이터 전달

맵 타일, 몬스터 배치, 아이템 위치 등을 생성한 후 던전 관리자에게 전달할 때 생성기가 데이터를 더 이상 소유할 필요가 없다면 이동을 고려할 수 있습니다.

```cpp
void SetData(DungeonData&& newData)
{
    dungeonData = std::move(newData);
}
```

`newData`라는 표현식은 lvalue이므로 내부에서 다시 std::move를 사용합니다. 실제 이동 방식은 DungeonData의 멤버와 이동 연산 구현에 따라 결정됩니다.

### Unreal Engine

```cpp
TArray<FMonsterData> SpawnList;
// 스폰 데이터 생성
TArray<FMonsterData> ActiveList = MoveTemp(SpawnList);
```

MoveTemp는 std::move와 유사한 목적의 함수입니다. 인벤토리, 스폰 목록, 절차적 맵 데이터, 로딩 데이터 등 큰 데이터의 소유권을 넘길 때 유용할 수 있습니다. UObject와 AActor 자체의 수명 관리는 일반 C++ 값 객체의 이동과 구분해야 합니다.

### Unity C#

```csharp
List<int> a = new List<int>();
List<int> b = a;
```

C#에서 class 타입의 대입은 참조를 복사하므로 두 변수가 같은 객체를 참조합니다. C++의 자원 소유권 이전과 동일한 개념이 아닙니다.

## 요약

- 이동 의미론: 자원 소유권 이전 및 재사용
- std::move: 이동 대상으로 캐스팅 (실제 이동은 이동 연산이 수행)
- 이동 생성자: 새 객체에 자원 이전
- 이동 대입: 기존 자원 처리 후 새 자원 이전
- 이동된 객체: 수명 유지, 안전한 상태 필요
- noexcept: 예외 전파 방지 보장, 컨테이너 재배치 시 이동 선택에 도움
- 목적: 불필요한 메모리 할당과 데이터 복사 감소

## 면접 답변

**이동 의미론이란 무엇인가요?**

C++11부터 도입된 기능으로 기존 객체의 자원을 복제하는 대신 소유권을 이전하거나 재사용하는 방식입니다. Rvalue Reference를 기반으로 이동 생성자와 이동 대입 연산자를 사용하여 불필요한 메모리 할당과 데이터 복사를 줄일 수 있습니다.

**std::move는 실제로 데이터를 이동시키나요?**

아닙니다. std::move는 표현식을 이동 대상으로 취급할 수 있도록 캐스팅하며, 실제 이동은 선택된 이동 생성자 또는 이동 대입 연산자에서 수행됩니다.

**이동 생성자에 noexcept를 사용하는 이유는 무엇인가요?**

예외가 외부로 전파되지 않음을 보장하기 위해서입니다. vector는 재할당 과정에서 예외 안전성을 위해 이동 대신 복사를 선택할 수 있기 때문에, 실제로 예외가 전파되지 않는 이동 생성자의 noexcept 선언은 불필요한 복사를 줄이는 데 도움이 됩니다.

## 확인 질문 (선택 복습)

- 주소 복사와 자원 소유권 이전은 어떻게 다른가?
- 이동 생성자와 이동 대입 연산자의 차이는 무엇인가?
- std::move만 호출하면 실제로 자원이 이동하는가?
- const 객체에 std::move를 사용해도 복사가 발생할 수 있는 이유는 무엇인가?
- 이동된 객체를 사용할 때 주의할 점은 무엇인가?

## 다음 학습

복사 생략과 RVO·NRVO: 이동보다 더 나아가 복사와 이동 자체가 생략되는 경우를 이해합니다.

## 참고 자료

- [이전 학습: Lvalue와 Rvalue](24_lvalue_rvalue.md)
- [Rule of Five](23_rule_of_five.md)
- [cppreference - std::move](https://en.cppreference.com/w/cpp/utility/move)
- [cppreference - Move constructor](https://en.cppreference.com/w/cpp/language/move_constructor)
- [cppreference - std::move_if_noexcept](https://en.cppreference.com/w/cpp/utility/move_if_noexcept)
