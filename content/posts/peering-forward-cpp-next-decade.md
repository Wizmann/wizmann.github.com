---
title: "展望未来十年：C++ 的下一步 —— Herb Sutter @ CppCon 2024"
date: 2025-09-29T10:00:00+08:00
slug: "peering-forward-cpp-next-decade"
categories:
  - "C++"
tags:
  - "C++"
  - "CppCon"
  - "Herb Sutter"
  - "编译期编程"
  - "安全性"
  - "反射"
  - "元类"
aliases:
  - "/peering-forward-cpp-next-decade.html"
---

Herb Sutter 在 CppCon 2024 的 keynote 里谈了 C++ 未来十年的几个方向：并发与并行的 `std::execution`、类型和内存安全、反射与代码生成，以及 Contracts。其中一些工作已经进入 C++26 的投票或合入流程，另一些还处于提案和原型阶段。

Keynote：[Peering Forward: C++’s Next Decade（CppCon 2024）](https://github.com/CppCon/CppCon2024/blob/main/Presentations/Peering_Forward_Cpps_Next_Decade.pdf)

## 三种安全

演讲先区分了三个容易混用的词。Software security 关注抵御恶意攻击和保护资产，比如电网、医院、银行和个人数据；software safety 关注软件对人、财产和环境造成的风险，比如医疗设备和自动驾驶。Programming language safety 则关心语言对程序正确性提供的静态和动态保证，可以帮助改善前两者。

Herb 将内存安全攻击称为一场进行中的冷战。对 C++ 来说，要处理的问题包括类型、边界、初始化和生命周期；这些问题也与严重的 CWE 缺陷类别相关。

## 安全 Profile

Stroustrup 和 Dos Reis 提出的 safety Profile 把一组安全规则放到编译期检查，目标是消除某一类缺陷。Profile 可以按代码范围逐步启用，让已有项目有机会增量迁移。演讲中的目标是在保持性能和控制能力的同时，让安全检查更容易采用，最终让开发者可以选择 opt-out，而不是只能靠人工保持警惕。

### 未初始化变量与 erroneous behavior

读取未初始化局部变量可能引发未定义行为，也可能造成信息泄露。C++26 引入 erroneous behavior 和 erroneous value 的概念，试图改善一部分未初始化读取的处理。演讲中估计，这类变化有望在重新编译后减少约 5%–10% 的漏洞或缺陷。

```cpp
auto f1() {
    char a[] = {'s','e','c','r','e','t'};
}

auto f2() {
    char a[6];           // 未初始化
    print(a);            // C++26: 打印“错误值”（绝不会是 "secret"）
}

int main() { f1(); f2(); }
```

上面的示例展示了复用栈空间时可能发生的泄露。代码中的“绝不会是 secret”是演讲示例的简化说法，实际保证还要结合 C++26 对 erroneous value、erroneous behavior 及实现的规定判断，不能把它理解成所有未初始化读取都安全。

Herb 也讨论了为什么不统一做零初始化：零未必是有意义的值，填零可能掩盖问题，大对象还要承担写入成本。需要选择 indeterminate 行为时，可以使用 `int a [[indeterminate]];`。

### 初始化和边界检查

演讲提出，初始化检查的目标可以是 definite initialization：变量第一次使用前，在每条路径上都已经完成初始化，而不必强制每个声明立即初始化。Cpp2 中已有原型，局部变量可以先声明，再通过直接构造或 out 参数填充，只要使用前完成构造即可。C# 和 Ada 也有类似的实践。

边界检查方面，Cpp2 原型可以在连续容器的 `a[b]` 调用点加入 `0 <= b && b < size(a)` 检查，并通过可定制的契约处理违例。这种方式不要求修改 STL 或多数容器实现，也可以处理尚未衰变的 C 数组。演讲设想将来通过 bounds Profile 启用类似检查：

```cpp
//   int              a[] = {1,2,3};
//   std::vector<int> a   = {1,2,3};

print(a[1]);  // ok
print(a[3]);  // 触发边界违例（在 Cpp2 原型中通过契约报告）
```

## 反射与代码生成

Herb 认为反射和代码生成会是未来十年 C++ 的重要方向。它们和 `constexpr` 一起，让原本由外部工具或繁琐模板完成的一部分工作进入编译期。

### P2996：命令行解析

```cpp
struct MyOpts {
    std::string file_name = "input.txt"; // --file_name <string>
    int         count     = 1;           // --count <int>
};

int main(int argc, char* argv[]) {
    MyOpts opts = parse_options<MyOpts>(
        std::vector<std::string_view>(argv+1, argv+argc));
    std::cout << "opts.file="  << opts.file_name << '\n';
    std::cout << "opts.count=" << opts.count     << '\n';
}
```

`parse_options` 可以利用反射枚举数据成员，读取标识符和类型，再通过 splice 等机制生成解析逻辑。演讲示例中涉及 `nonstatic_data_members_of`、`identifier_of` 和 `type_of`。

当时已有 EDG 和 Clang 原型跟进 P2996，分别由 Daveed Vandevoorde、Dan Katz/Bloomberg 等人参与；Lock3、Circle 和 cppfront 也有相关探索。

### P0707：metaclass

一个接口类通常要写纯虚函数、虚析构函数和禁止复制的声明：

```cpp
class IFoo {
public:
  virtual int  f() = 0;
  virtual void g(std::string) = 0;
  virtual ~IFoo() = default;
  IFoo() = default;
  IFoo(IFoo const&) = delete;
  void operator=(IFoo const&) = delete;
};
```

演讲展示的 metaclass 语法尝试把这些约束放进 `interface`：

```cpp
class(interface) IFoo {
  int  f();
  void g(std::string);
};
```

这里的 `interface(...)` 元函数可以在编译期反射原型，生成纯虚接口和相应约束。幻灯中的实现片段使用了 `identifier_of`、`members_of`、`return_type_of` 和 `parameter_list_of` 等元函数。这是提案和原型方向，不能直接当成当前标准 C++ 语法。

演讲提出了三个设计目标：源代码中的信息（包括属性、默认值）应当可以反射；手写源代码能表达的内容，包括类型、自由函数和 `std::` 模板特化，应当可以生成；手写或生成的代码应当可查看、pretty-print 和调试。目标还包括在编译期生成 `.winmd` 等产物。

## 外部工具与编译期生成

反射和生成也可能减少一些项目对外部代码生成步骤的依赖。演讲列出了几个设想：Qt 可以用 `class(Qclass)` 和 `property/signal/slot` 表达原来由 moc 处理的内容；COM/WinRT 可以用 `class(rt_interface<...>)` 和 `property<UINT, SomeClass>` 表达 IDL 语义；粒子物理项目 podio 的 YAML 数据模型也可以尝试迁入 `class(podio::datatype)`，通过 `constexpr` 字符串和生成逻辑得到对应产物。

另一个例子是 instrumented vector：先反射一个模板实体，再在 `operator[]` 等位置加入计数、日志或检查逻辑。编译期 regex 则展示了 CTRE 和 cppfront 的 `@regex` 如何在编译期解析表达式并生成专用匹配器。

## GPU 与设计目标

演讲还把 `constexpr` 和 GPU 编程放在一起讨论：尽量让同一门 C++ 语言适用于不同的执行阶段和目标，避免引入彼此割裂的特殊循环或方言。

这些能力要真正组合起来，还需要端到端的目标用例。Herb 提到 P0707 元函数、Andrei 的 instrumented_vector，以及“反射一个类型再原样生成”的恒等变换，也建议借鉴 C#、D、Lock3 和 cppfront 的经验。反射和生成能否简化复杂模板与表达式模板，最终还要看标准化后的接口能否支撑这些实际场景。
