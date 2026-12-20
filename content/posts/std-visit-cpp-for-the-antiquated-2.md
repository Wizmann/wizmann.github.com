---
title: "动手实现std::visit - C++ for the Antiquated（之二）"
date: 2025-01-01T00:00:00+08:00
slug: "std-visit-cpp-for-the-antiquated-2"
tags:
  - "cpp"
  - "modern cpp"
aliases:
  - "/std-visit-cpp-for-the-antiquated-2.html"
---

## `std::variant` 与 `std::visit`

C++17 的 `std::variant` 可以在一组编译期确定的类型中保存一个值。它会记录当前保存的是哪一种类型，访问时也可以检查类型；对于需要在同一个容器里放不同类型对象的场景，比手工维护 `union` 和类型标记方便不少。

`std::visit` 接收一个可调用对象，根据 `variant` 当前保存的类型调用对应的处理逻辑。例如：

```cpp
#include <iostream>
#include <vector>
#include <variant>
#include <type_traits>

template<typename T>
inline constexpr bool always_false_v = false;

int main() {
    std::vector<std::variant<int, float, std::string>> items {
        10,
        3.14f,
        "foobar"
    };

    for (const auto& item : items) {
        std::visit([](const auto& arg) {
            using T = std::decay_t<decltype(arg)>;
            if constexpr (std::is_same_v<T, int>) {
                std::cout << "int: " << arg << std::endl;
            } else if constexpr (std::is_same_v<T, float>) {
                std::cout << "float: " << arg << std::endl;
            } else if constexpr (std::is_same_v<T, std::string>) {
                std::cout << "std::string: " << arg << std::endl;
            } else {
                static_assert(always_false_v<T>, "Unhandled type!");
            }
        }, item);
    }

    return 0;
}
```

这里的 `vector` 保存了整数、浮点数和字符串三种类型。泛型 lambda 通过 `if constexpr` 和 `std::is_same_v` 为各个类型选择处理分支；最后的 `static_assert` 借助依赖模板参数 `T` 的 `always_false_v<T>`，用来在漏掉某个候选类型时触发编译期报错。

`variant` 还可能在某些异常情况下进入 `valueless_by_exception` 状态。`std::monostate` 则是一个可以主动放进类型列表的空类型，二者不是一回事。

## 使用传统 C++ 实现 `std::visit`

普通 `union` 不会自动记录当前活跃的成员。C++11 之后它也可以包含 `std::string` 这样的非平凡类型，但需要自己处理构造、析构和访问检查。下面先看标准库提供的访问方式：

```cpp
#include <iostream>
#include <vector>
#include <variant>
#include <type_traits>

struct Visitor {
    int operator()(const int& item) const {
        std::cout << "int: " << item << std::endl;
        return 0;
    }

    int operator()(const float& item) const {
        std::cout << "float: " << item << std::endl;
        return 1;
    }

    int operator()(const std::string& item) const {
        std::cout << "string: " << item << std::endl;
        return 2;
    }
};

int main() {
    std::variant<int, float, std::string> item(114.514f);

    // 获取当前类型的索引
    std::cout << item.index() << std::endl; // 输出: 1 (float 的索引)

    // 获取当前存储的值
    std::cout << std::get<float>(item) << std::endl; // 输出: 114.514

    try {
        std::cout << std::get<int>(item) << std::endl;
    } catch (const std::bad_variant_access& e) {
        std::cout << e.what() << std::endl; // 类型不匹配，抛出异常
    }

    // 使用 Visitor 访问值
    std::cout << std::visit(Visitor{}, item) << std::endl; // 输出: 1 (float 类型返回 1)

    return 0;
}
```

`index()` 返回当前值在类型列表中的索引。`std::get<T>` 在类型不匹配时抛出 `std::bad_variant_access`，而 `std::visit` 根据运行时保存的类型选择可调用对象的对应重载。各候选类型的调用则需要在编译期合法。

### 基本框架

下面实现一个简化版 `MyVariant`。它的目的只是展示类型索引和访问分派，并不覆盖标准库实现所需的对象生命周期、异常安全等细节。

```cpp
template <typename... Ts>
class MyVariant {
public:
    template <typename T>
    MyVariant(const T& item) {
        setValue(item);
    }
    
private:
    template <typename T>
    void setValue(const T& item) {
        // TODO
    }
    
    // 用于存储“联合体”的数据
    union Storage {
        Storage() {}
        ~Storage() {}
        std::aligned_union_t<0, Ts...> data;
    } storage;
};
```

### 类型索引

使用模板递归和 `constexpr`，可以在编译期查找类型在列表中的位置：

```cpp
template <std::size_t N, typename... Types>
using TupleElement = typename std::tuple_element<N, std::tuple<Types...>>::type;

template <typename T, typename... Types>
struct TypeIndex;

template <typename T, typename First, typename... Rest>
struct TypeIndex<T, First, Rest...> {
    static constexpr int value = std::is_same<T, First>::value 
        ? 0 
        : (TypeIndex<T, Rest...>::value == -1 ? -1 : TypeIndex<T, Rest...>::value + 1);
};

template <typename T>
struct TypeIndex<T> {
    static constexpr int value = -1;
};

template <typename T, typename... Ts>
constexpr bool containsType() {
    return TypeIndex<T, Ts...>::value != -1;
}
```

再通过 `setValue()` 构造对象，并保存对应的类型索引。代码还省略了 `typeIndex`、`getTypeIndex()` 等声明，不能直接拼成完整实现：

```cpp
template <typename... Ts>
template <typename T>
void MyVariant<Ts...>::setValue(const T& item) {
    using TargetType = std::decay_t<T>;
    static_assert(containsType<TargetType>(), "Type not supported");
    new (&storage.data) TargetType(item);
    typeIndex = getTypeIndex<TargetType>();
}
```

### 访问值

`get()` 通过保存的 `typeIndex` 检查请求的类型；`MyGet` 则提供类似 `std::get<T>` 的接口。

```cpp
template <typename... Ts>
class MyVariant;

template <typename T, typename... Ts>
T& MyGet(MyVariant<Ts...>& var) {
    return var.template get<T>();
}

template <typename... Ts>
template <typename T>
T& MyVariant<Ts...>::get() {
    using TargetType = std::decay_t<T>;
    if (TypeIndex<T, Ts...>::value != typeIndex) {
        throw std::runtime_error("Wrong type");
    }
    return *reinterpret_cast<TargetType*>(&storage.data);
}
```

### 访问器分派

最后递归检查各个类型的索引，找到当前类型后交给 visitor 处理：

```cpp
template <std::size_t N, typename... Types>
using TupleElement = typename std::tuple_element<N, std::tuple<Types...>>::type;

template <typename... Ts>
template <typename TVisitor>
auto MyVariant<Ts...>::visit(TVisitor&& visitor) {
    using FirstType = TupleElement<0, Ts...>;
    using RetT = decltype(visitor(std::declval<FirstType>()));

    return visitImpl<RetT, TVisitor, Ts...>(std::forward<TVisitor>(visitor));
}

template <typename... Ts>
template <typename RetT, typename TVisitor, typename First, typename... Rest>
RetT MyVariant<Ts...>::visitImpl(TVisitor&& visitor) {
    if (getTypeIndex<First>() == typeIndex) {
        return visitor(get<First>());
    } else {
        // 递归访问剩余的类型
        return visitImpl<RetT, TVisitor, Rest...>(std::forward<TVisitor>(visitor));
    }
}

template <typename... Ts>
template <typename RetT, typename TVisitor>
RetT MyVariant<Ts...>::visitImpl([[maybe_unused]]TVisitor&& visitor) {
    // 基础情况：所有类型都已检查，未找到匹配的类型
    throw std::runtime_error("Wrong type");
}
```

这种实现能帮助理解按类型索引分派的过程。完整的 `std::variant` 还要处理非平凡对象的构造和析构、复制移动、异常状态等问题，不能直接用这个简化版本替代。
