---
title: "std::visit实现运行时多态 - C++ for the Antiquated（之三）"
date: 2025-01-04T00:00:00+08:00
slug: "std-visit-polymorphism-cpp-for-the-antiquated-3"
tags:
  - "cpp"
  - "modern cpp"
aliases:
  - "/std-visit-polymorphism-cpp-for-the-antiquated-3.html"
---

C++ 中提到运行时多态，通常想到的是基类接口和虚函数，也就是子类型多态（Subtype Polymorphism）。上一篇介绍了 `std::variant` 和 `std::visit`，我们也可以用它们保存不同类型，再根据当前类型执行不同的操作。

这里把重载等按类型选择操作的方式称为临时多态（Ad-hoc Polymorphism）。C++ 模板还提供参数化多态（Parametric Polymorphism），这篇先不展开，主要看看虚函数和 `variant` 在运行时分派上的区别。

## 类型标记与分派

虚函数通常通过 vptr 和 vtable 实现动态分派。另一种做法是在对象旁边保存类型标记，使用 `switch` 选择操作。下面用传统 C++ 写一个简化的例子；关于 `std::visit` 的实现可以参考本系列的“动手实现std::visit”。

```cpp
#include <iostream>
#include <string>
#include <cassert>

enum EType : uint8_t {
    TYPE_Int = 0,
    TYPE_Float = 1,
    TYPE_String = 2,
};

struct MyVariant {
    EType type;
    void* obj;
};

void MyVisitor(MyVariant& var) {
    switch (var.type) {
        case TYPE_Int: 
            std::cout << "Int: " << *(int*)var.obj << std::endl;
            break;
        case TYPE_Float:
            std::cout << "Float: " << *(float*)var.obj << std::endl;
            break;
        case TYPE_String:
            std::cout << "String: " << *(std::string*)var.obj << std::endl;
            break;
        default:
            assert(false && "Unknown type!");
            break;
    }
}

int main() {
    int i = 42;
    float f = 3.14f;
    std::string s = "Hello";

    MyVariant var1 = {TYPE_Int, &i};
    MyVariant var2 = {TYPE_Float, &f};
    MyVariant var3 = {TYPE_String, &s};

    MyVisitor(var1);
    MyVisitor(var2);
    MyVisitor(var3);

    return 0;
}
```

`MyVariant` 的 `type` 保存类型标记，`obj` 指向实际对象。`MyVisitor` 根据标记转回相应类型并打印。这里需要程序员自己保证标记与指针匹配，`assert` 只检查未知标记，也会在关闭断言时失效。

类型多起来后，可以考虑分派方式的成本，例如线性分支或二分查找。不过编译器可能把 `switch` 优化成跳转表，实际效果还是需要测量。

## 性能比较

下面对比三种实现：

* 使用虚函数实现的[代码](https://gist.github.com/Wizmann/df65af6d214c3b4ae296363839477b94)
* 使用 `std::visit` + `std::variant<object>` 实现的[代码](https://gist.github.com/Wizmann/f1494312a8e0cf30b97e9d8580fa9d6d)
* 使用 `std::visit` + `std::variant<ptr>` 实现的[代码](https://gist.github.com/Wizmann/a25708bcd732df8f6e3d158f7105b6c9)

结果如下：

```
# 使用g++ --std=c++17 -O2编译运行

# 使用虚函数实现
Total Object Creation Time: 55.53 ms
Total Visit Time: 6.99 ms

# 使用std::visit + std::variant<object>实现
Total Object Creation Time: 26.88 ms
Total Visit Time: 5.93 ms

# 使用std::visit + std::variant<ptr>实现
Total Object Creation Time: 52.15 ms
Total Visit Time: 6.05 ms
```

这个测试中几种访问方式的时间比较接近，`std::visit` 略快。对象创建时间的差距更大：保存对象的 `variant` 可以把元素放在连续容器中，减少逐个分配对象的开销，代价是每个元素都要容纳最大的候选类型。结果依赖具体实现和测试条件，不能据此断定 `std::visit` 总比虚函数快；虚函数本身也不要求每个对象单独分配。

## Visitor 模式

Visitor 模式将数据结构和对数据的操作分开。传统实现可以让资源对象接受一个 visitor：

```cpp
struct IVisitor;

struct IResource {
    virtual void accept(IVisitor* visitor) = 0;
};
struct IVisitor {
    virtual void visit(IResource* res) = 0;
};

class MyResource : public IResource {
public:
    void accept(IVisitor* visitor) override {
        visitor->visit(this);
    }
};

class MyVisitor : public IVisitor {
public:
    void visit(IResource* res) override {
        // 处理资源
    }
};
```

这个例子通过虚函数间接调用 `visit`，但传给 visitor 的接口是 `IResource*`，无法直接区分具体资源类型，需要增加接口或采用其他分派方式。

### 使用 `std::visit`

如果资源类型的集合是固定的，也可以用 `variant` 保存对象，把不同类型的处理放在一个 visitor 里：

```cpp
using ResourceUnion = std::variant<ResourceA, ResourceB, ResourceC>;

std::vector<ResourceUnion> resources;
for (auto& res : resources) {
    std::visit([](auto& res) {
        using T = std::decay_t<decltype(res)>;
        if constexpr (std::is_same_v<T, ResourceA>) {
            // 处理类型为 ResourceA 的资源
        } else if constexpr (std::is_same_v<T, ResourceB>) {
            // 处理类型为 ResourceB 的资源
        } else if constexpr (std::is_same_v<T, ResourceC>) {
            // 处理类型为 ResourceC 的资源
        } else {
            static_assert(always_false_v<T>, "Unhandled type!");
        }
    }, res);
}
```

这种写法不需要资源类继承同一个基类，编译器也会检查 visitor 对各候选类型的调用。

`variant` 方便增加新的操作，但增加资源类型时，类型列表和相关 visitor 都可能需要修改；当 visitor 很多时，各类型的行为也会散落在不同函数中。相比之下，虚函数接口更适合在不改调用方的情况下扩展派生类型。性能上还要考虑对象布局和内存分配，不能只比较一次间接调用。

## 参考

* C++20高级编程（罗能） —— 1.6 运行时多态
* [深入理解面向对象中的多态](https://wiyi.org/polymorphism-in-java.html)
* [C++ 访问者模式讲解和代码示例](https://refactoringguru.cn/design-patterns/visitor/cpp/example)
