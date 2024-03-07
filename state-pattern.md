A -> B,
B -> A,
B -> C,
C -> D
의 상태를 가지면서 B -> C가 되기위해서는 B 이전의 상태가 A일 때만 가능한 조건이 있는  스테이트 다이어그램과 코드로 표현해줘

ChatGPT
이러한 조건부 상태 전환을 포함하는 스테이트 다이어그램과 C++ 코드를 설계할 때, 상태 B에서 C로의 전환은 B의 이전 상태가 A였을 때만 가능하다는 조건을 만족해야 합니다. 이를 구현하기 위해, 상태 B에서 이전 상태를 확인할 수 있는 메커니즘을 추가해야 합니다.

스테이트 다이어그램
```scss
Copy code
[A] --> [B] --(if previous A)--> [C] --> [D]
 |       ^       |
 |_______|       |
         |_______|
```
C++ 코드 예제
이 예제에서는 Context 클래스가 현재 상태와 이전 상태를 추적하도록 설계합니다. 이를 통해 상태 B에서 C로의 전환 조건을 확인할 수 있습니다.
```cpp
#include <iostream>
#include <memory>

class State;
class ConcreteStateA;
class ConcreteStateB;
class ConcreteStateC;
class ConcreteStateD;

class Context {
private:
    std::unique_ptr<State> currentState;
    std::unique_ptr<State> previousState;
public:
    void transitionTo(std::unique_ptr<State> newState) {
        previousState = std::move(currentState);
        currentState = std::move(newState);
        currentState->enter(*this);
    }
    bool wasPreviousStateA() const {
        return dynamic_cast<ConcreteStateA*>(previousState.get()) != nullptr;
    }
};

class State {
public:
    virtual ~State() = default;
    virtual void enter(Context& context) = 0;
};

class ConcreteStateA : public State {
public:
    void enter(Context& context) override {
        std::cout << "Entering State A." << std::endl;
    }
};

class ConcreteStateB : public State {
public:
    void enter(Context& context) override {
        std::cout << "Entering State B." << std::endl;
        if (context.wasPreviousStateA()) {
            context.transitionTo(std::make_unique<ConcreteStateC>());
        } else {
            context.transitionTo(std::make_unique<ConcreteStateA>());
        }
    }
};

class ConcreteStateC : public State {
public:
    void enter(Context& context) override {
        std::cout << "Entering State C." << std::endl;
        context.transitionTo(std::make_unique<ConcreteStateD>());
    }
};

class ConcreteStateD : public State {
public:
    void enter(Context& context) override {
        std::cout << "Entering State D. Final state." << std::endl;
    }
};

int main() {
    Context context;
    context.transitionTo(std::make_unique<ConcreteStateA>());
    context.transitionTo(std::make_unique<ConcreteStateB>());
    // The next state will be C if the previous state was A, as per the condition.
    // Then it automatically transitions to D as per the logic in State C.
    return 0;
}
```
이 코드는 Context 클래스가 현재 상태(currentState)와 이전 상태(previousState)를 관리하도록 구현합니다. Context::transitionTo 메서드는 새 상태로의 전환을 처리하며, 이전 상태를 현재 상태로 업데이트합니다. 상태 B에서는 Context::wasPreviousStateA 메서드를 호출하여 이전 상태가 A였는지 확인하고, 이 조건에 따라 다음 상태를 결정합니다.

이 구현은 상태 B에서 C로의 전환을 이전 상태가 A였을 때만 허용하는 조건을 만족시킵니다. 상태 C에서는 자동으로 상태 D로 전환됩니다.

setState  == Init, Do, Final
request == check_o