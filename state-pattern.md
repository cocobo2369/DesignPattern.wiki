```cpp
#include <iostream>
#include <memory>

// State 추상 기본 클래스
class State {
public:
    virtual ~State() = default;
    virtual void handleRequest() = 0;
};

// Concrete States
class ConcreteStateA : public State {
public:
    void handleRequest() override {
        std::cout << "ConcreteStateA handles request." << std::endl;
    }
};

class ConcreteStateB : public State {
public:
    void handleRequest() override {
        std::cout << "ConcreteStateB handles request." << std::endl;
    }
};

// Context 클래스
class Context {
private:
    std::unique_ptr<State> state;
public:
    Context(std::unique_ptr<State> state) : state(std::move(state)) {}

    void setState(std::unique_ptr<State> newState) {
        state = std::move(newState);
    }

    void request() {
        state->handleRequest();
    }
};

int main() {
    // 초기 상태를 ConcreteStateA로 설정
    Context context(std::make_unique<ConcreteStateA>());
    context.request(); // "ConcreteStateA handles request."

    // 상태를 ConcreteStateB로 변경
    context.setState(std::make_unique<ConcreteStateB>());
    context.request(); // "ConcreteStateB handles request."

    return 0;
}
```

setState  == Init, Do, Final
request == check_o