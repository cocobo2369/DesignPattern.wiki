# context class는 이전상태의 정보를 알아야하지만 이전상태의 객체는 멤버로 갖지 않도록 하는 방법
context class 는 현재상태만 사용할 수 있도록 하기 위함

```cpp
#include <iostream>
#include <memory>
#include <string>

// State 인터페이스 정의
class State {
public:
    virtual ~State() = default;
    virtual void handleRequest() = 0;
    virtual std::string getStateName() const = 0;
};

// ConcreteState A
class ConcreteStateA : public State {
public:
    void handleRequest() override {
        std::cout << "State A is handling the request." << std::endl;
    }

    std::string getStateName() const override {
        return "State A";
    }
};

// ConcreteState B
class ConcreteStateB : public State {
public:
    void handleRequest() override {
        std::cout << "State B is handling the request." << std::endl;
    }

    std::string getStateName() const override {
        return "State B";
    }
};

// Context 클래스 정의
class Context {
private:
    std::shared_ptr<State> currentState;
    std::string previousStateName;

public:
    Context() : currentState(std::make_shared<ConcreteStateA>()), previousStateName("") {} // 기본 상태 A로 초기화

    // 현재 상태 변경
    void setState(std::shared_ptr<State> newState) {
        if (currentState != newState) {
            previousStateName = currentState->getStateName();
            currentState = newState;
            std::cout << "State changed from " << previousStateName
                      << " to " << currentState->getStateName() << "." << std::endl;
        }
    }

    void request() {
        currentState->handleRequest();
    }

    // 현재 상태 정보 외부에 노출
    std::string getCurrentStateName() const {
        return currentState->getStateName();
    }

    // 이전 상태 이름 확인 (필요한 경우에만 사용)
    std::string getPreviousStateName() const {
        return previousStateName;
    }
};

// 메인 함수
int main() {
    Context context;

    // 처음 요청 (기본 상태 A)
    context.request();
    std::cout << "Current state: " << context.getCurrentStateName() << std::endl;

    // 상태 변경 to B
    context.setState(std::make_shared<ConcreteStateB>());

    // 요청 (상태 B)
    context.request();
    std::cout << "Current state: " << context.getCurrentStateName() << std::endl;
    std::cout << "Previous state was: " << context.getPreviousStateName() << std::endl;

    return 0;
}

```

# context class는 이전상태의 정보를 알아야하지만 이전상태의 객체는 멤버로 갖지 않도록 해줘
```cpp
#include <iostream>
#include <memory>
#include <string>
#include <unordered_map>

// State 인터페이스 정의
class State {
public:
    virtual ~State() = default;
    virtual void handleRequest() = 0;
    virtual std::string getStateName() const = 0;
};

// ConcreteState A
class ConcreteStateA : public State {
public:
    void handleRequest() override {
        std::cout << "State A is handling the request." << std::endl;
    }

    std::string getStateName() const override {
        return "State A";
    }
};

// ConcreteState B
class ConcreteStateB : public State {
public:
    void handleRequest() override {
        std::cout << "State B is handling the request." << std::endl;
    }

    std::string getStateName() const override {
        return "State B";
    }
};

// Context 클래스 정의
class Context {
private:
    std::shared_ptr<State> currentState;
    std::shared_ptr<State> previousState;

public:
    Context() : currentState(std::make_shared<ConcreteStateA>()), previousState(nullptr) {} // 기본 상태 A로 초기화

    // 현재 상태 변경
    void setState(std::shared_ptr<State> newState) {
        if (currentState != newState) {
            previousState = currentState; // 이전 상태 저장
            currentState = newState;
            std::cout << "State changed to " << currentState->getStateName() << "." << std::endl;
        }
    }

    // 이전 상태로 돌아가기
    void revertToPreviousState() {
        if (previousState != nullptr) {
            currentState = previousState;
            std::cout << "Reverted to previous state: " << currentState->getStateName() << "." << std::endl;
            previousState = nullptr; // 이전 상태를 초기화
        } else {
            std::cout << "No previous state to revert to." << std::endl;
        }
    }

    void request() {
        currentState->handleRequest();
    }

    // 현재 상태 정보 외부에 노출
    std::string getCurrentStateName() const {
        return currentState->getStateName();
    }
};

// 메인 함수
int main() {
    Context context;

    // 처음 요청 (기본 상태 A)
    context.request();
    std::cout << "Current state: " << context.getCurrentStateName() << std::endl;

    // 상태 변경 to B
    context.setState(std::make_shared<ConcreteStateB>());

    // 요청 (상태 B)
    context.request();
    std::cout << "Current state: " << context.getCurrentStateName() << std::endl;

    // 이전 상태로 돌아가기
    context.revertToPreviousState();

    // 요청 (상태 A)
    context.request();
    std::cout << "Current state: " << context.getCurrentStateName() << std::endl;

    return 0;
}
```