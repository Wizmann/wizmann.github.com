---
title: "constexpr详解 - C++ for the Antiquated（之一）"
date: 2024-12-28T00:00:00+08:00
slug: "constexpr-cpp-for-the-antiquated-1"
tags:
  - "cpp"
  - "modern cpp"
aliases:
  - "/constexpr-cpp-for-the-antiquated-1.html"
---

`const` 可以让变量不能通过这个名字修改，但我们有时还需要一个编译时就确定的值，比如数组大小或模板参数。C++11 引入的 `constexpr` 就是用来表达常量求值的，后续标准也逐渐放宽了它能做的事情。

## `const` 与常量表达式

先看几个传统的 `const` 用法：

```cpp
#define CONSTANT_1 114514  // 宏也是一种常量
const char* helloworld1 = "helloworld";  // const 字符串
const int value1 = 1;  // 常量值
const int value2 = 2;
const int value3 = value1 + value2;  // 运行时计算
const int value8 = pow(value2, value3); 

const int arr_pow_of_2[] = {1, 2, 4};  // 数组初始化
```

`const` 表示不可修改，并不单独保证初始化表达式一定能在编译期求值。上面的整数常量中，`value1`、`value2` 和 `value3` 可用于常量表达式；`pow` 的结果则要看语言标准和库实现。代码里的“运行时计算”注释不适用于所有这些变量。

`const` 对象也有地址。下面的例子通过 `const` 引用取得原本非 `const` 的对象，再用 `const_cast` 修改它：

```cpp
#include <cstdio>
#include <cstdint>
#include <iostream>
#include <cmath>

void MakeChange(const int& x) {
    *(const_cast<int*>(&x)) = x + 1;
}

int main() {
    int x = 1;
    MakeChange(x);
    std::cout << x << std::endl; // 输出：2
    return 0;
}
```

这里原对象 `x` 不是 `const`，所以可以修改；如果原对象本身声明为 `const`，通过这样的转换写入会产生未定义行为。

### `constexpr` 变量

用 `constexpr` 声明变量时，初始化必须满足常量表达式的要求。例如：

```cpp
constexpr const char* helloworld1 = "helloworld";
constexpr int value1 = 1;
constexpr int value2 = 2;
constexpr int value3 = value1 + value2;  // 编译期计算
constexpr int value8 = pow(value2, value3);  // 编译期计算

// 编译期初始化数组
constexpr const int arr_pow_of_2[] = {1, 2, 4};  
```

这里 `pow` 的写法需要留意：C++26 之前标准库并不要求 `std::pow` 是 `constexpr`，能否通过编译取决于标准版本和实现。指针变量 `helloworld1` 本身是常量，所指向的字符串字面量也不能修改。

## `constexpr` 函数

`constexpr` 函数既可以参与常量求值，也可以像普通函数一样在运行时调用。下面用循环计算 Fibonacci 数：

```cpp
constexpr uint64_t MOD = (1LL << 62) - 1;  // 编译时常量

constexpr uint64_t fib(uint64_t n) {
    uint64_t a = 0, b = 1;
    for (int i = 0; i < n; ++i) {
        uint64_t temp = a + b;
        a = b;
        b = temp % MOD;
    }
    return b;
}

int main() {
    // 在编译期计算 Fibonacci 数列
    constexpr uint64_t result = fib(123456);  
    std::cout << result << std::endl;
    return 0;
}
```

`result` 声明为 `constexpr`，因此这里的调用必须在编译期求值。循环版本返回的是以 `0, 1` 起始的 Fibonacci 数列的第 `n+1` 项，并对 `MOD` 取模；循环和大量求值可能触及编译器的常量求值步数限制，增加编译时间。递归版本还可能碰到递归深度限制。

### 与模板元编程的比较

在 `constexpr` 函数出现之前，也可以通过递归模板完成类似的计算：

```cpp
const uint64_t MOD = 1999;

template <uint64_t N>
struct Fibonacci {
    static const uint64_t value = (Fibonacci<N - 1>::value + Fibonacci<N - 2>::value) % MOD;
};

template <> struct Fibonacci<0> { static const uint64_t value = 0; };
template <> struct Fibonacci<1> { static const uint64_t value = 1; };

int main() {
    std::cout << "Fibonacci(40): " << Fibonacci<40>::value << std::endl;
    return 0;
}
```

`Fibonacci<N>` 通过模板实例化递归计算第 N 项。相比之下，前面的 `constexpr` 函数可以用普通循环表达计算过程，读起来更接近平时写的代码。

### C++14 的扩展

C++14 放宽了 `constexpr` 函数的限制，允许使用初始化过的局部变量、`if`、`switch` 和循环，也允许在常量求值期间修改生命周期合适的局部对象或引用所指对象。它还允许返回 `void`。当时仍不能在函数中声明 `static` 或 `thread_local` 变量，也不能使用 `goto`；后续标准对部分限制又做了调整。

## 常量表达式与函数模板

函数模板也可以声明为 `constexpr`：

```cpp
#include <cstdio>
#include <cstdint>

template <typename T>
constexpr T square(T x) {
    return x * x;
}

int main() {
    constexpr uint64_t square2 = square(2);       // 计算常量的平方
    constexpr double square2_0 = square(2.0);     // 计算浮点数的平方
    printf("%lu\t%.04lf\n", square2, square2_0);  // 输出结果
    return 0;
}
```

`square` 会按参数类型实例化。在这个例子中，两个结果都用 `constexpr` 声明，因此调用必须在编译期完成；换成运行时参数，函数依然可以调用，但不再要求常量求值。

## 动态内存分配

C++20 允许常量求值过程进行受限制的动态分配，分配的内存需要在同一次求值结束前释放。`std::array` 将元素存储在对象内部，不需要自己进行动态分配，因此可以在满足常量表达式条件时初始化、修改并返回：

```cpp
#include <cstdio>
#include <cstdint>
#include <vector>
#include <array>

template <int maxstep=100>
constexpr std::array<int, maxstep> Collatz(int x) {
    std::array<int, maxstep> path;
    int idx = 0;
    while (true) {
        path[idx++] = x;
        if (x == 1) {
            break;
        }
        if (x % 2 == 0) {
            x /= 2;
        } else if (x % 2 == 1) {
            x = x * 3 + 1;
        }
    }
    return path;
}


int main() {
    constexpr auto path = Collatz(12345);
    for (auto item : path) {
        if (item == 0) {
            break;
        }
        printf("%d\n", item);
    }
    return 0;
}
```

这段代码还需要检查数组容量和初始化：`path` 可能写越界，未写入的元素也没有显式初始化，在要求常量求值的上下文中可能导致编译失败。

`std::vector` 或 `std::string` 在 C++20 中可以作为常量求值过程中的临时对象使用。若它们持有的动态分配仍留到求值结束，就不能把这块内存作为常量表达式结果带出去：

```cpp
#include <cstdio>
#include <cstdint>
#include <vector>
#include <array>
#include <string>

constexpr int square(int x) {
    return x * x;
}

constexpr int CountPrimes(int n) {
    std::vector<int> primes{2, 3};
    for (int i = 5; i <= n; i += 2) {
        bool flag = true;
        for (auto prime : primes) {
            if (i % prime == 0) {
                flag = false;
                break;
            }
            if (square(prime) >= i) {
                break;
            }
        }
        if (flag) {
            primes.push_back(i);
        }
    }
    return primes.size();
}


int main() {
    constexpr int cnt = CountPrimes(100);
    printf("%d\n", cnt);
    return 0;
}
```

## `constexpr virtual` 函数

C++20 允许虚函数声明为 `constexpr`。在常量求值中，只要能够确定调用的最终实现，并满足其他常量表达式要求，就可以计算虚函数调用的结果：

```cpp
#include <cstdio>
#include <cstdint>

struct Base {
    constexpr virtual int Value() const = 0; // 虚拟 constexpr 函数
};

struct Derived1 : Base {
    constexpr int Value() const override { return 1; }
};

struct Derived2 : Base {
    constexpr int Value() const override { return 2; }
};

constexpr int Calc() {
    Base* d1 = new Derived1(); // constexpr 中分配内存
    Base* d2 = new Derived2();
    int value = d1->Value() + d2->Value(); // 调用虚函数
    delete d1; // 必须释放内存
    delete d2;
    return value;
}

int main() {
    constexpr auto v = Calc(); // 在编译期计算
    printf("%d\n", v);
    return v;
}

```

这里通过基类指针调用派生类的 `Value()`，再释放求值期间分配的对象。`constexpr` 虚函数同样可以在运行时调用。这个示例通过基类指针删除派生对象，但基类没有虚析构函数，需要修正后才能安全使用。

## `if constexpr` 与类型判断

C++17 的 `if constexpr` 可以在模板实例化时选择分支，适合按类型特征选择实现：

```cpp
#include <cstdio>
#include <cstdint>
#include <iostream>
#include <cmath>
#include <type_traits>

template <typename T>
bool equal(const T& a, const T& b) {
    if constexpr (std::is_integral_v<T>) {
        return a == b; // 整数类型直接比较
    } else if constexpr (std::is_floating_point_v<T>) {
        return fabs(a - b) <= 1e-3; // 浮点数进行误差比较
    } else {
        static_assert(std::is_arithmetic_v<T> || std::is_pointer_v<T>, "not supported");
    }
}

int main() {
    std::cout << std::boolalpha;
    std::cout << equal(1, 1) << std::endl;                 // true
    std::cout << equal(1L, 1L) << std::endl;               // true
    std::cout << equal(1.0000001, 1.000002) << std::endl;  // true
    std::cout << equal(1.0000001, 2.000002) << std::endl;  // false
    return 0;
}
```

这里分别处理整数和浮点数。对于其他类型，示例的 `static_assert` 允许指针通过，但没有返回值，因此指针实例化仍有问题。

传统写法可以用 `std::enable_if` 实现类似的重载选择，不过声明会长一些：

```cpp
#include <type_traits>
#include <cmath>
#include <cstdio>

// 整数类型
template <typename T>
typename std::enable_if<std::is_integral<T>::value, bool>::type
equal(const T& a, const T& b) {
    return a == b;
}

// 浮点类型
template <typename T>
typename std::enable_if<std::is_floating_point<T>::value, bool>::type
equal(const T& a, const T& b) {
    return std::fabs(a - b) <= 1e-3;
}

// 其他类型
template <typename T>
typename std::enable_if<
    !(std::is_integral<T>::value || std::is_floating_point<T>::value), bool>::type
equal(const T& a, const T& b) {
    static_assert(std::is_arithmetic<T>::value || std::is_pointer<T>::value, "not supported");
    return false;
}

int main() {
    puts(equal(1, 1) ? "true" : "false");                      // 整数
    puts(equal(1.0000001, 1.000002) ? "true" : "false");        // 浮点
    return 0;
}
```

## `consteval`

C++20 的 `consteval` 用于声明 immediate function。对它的立即调用必须产生常量表达式，否则编译器会报错：

```cpp
#include <iostream>

// consteval 强制要求在编译时进行计算
consteval int factorial(int n) {
    return (n <= 1) ? 1 : (n * factorial(n - 1));
}

int main() {
    constexpr int result = factorial(5); // OK：在编译时计算
    std::cout << "Factorial of 5 is: " << result << std::endl;

    // int runtime = 5;
    // std::cout << "Factorial of runtime: " << factorial(runtime) << std::endl;
    // 错误：factorial 必须在编译时调用

    return 0;
}
```

相比之下，`constexpr` 函数在不要求常量求值的上下文中也可以作为普通函数调用。

## `constinit`

`constinit` 要求具有静态或线程存储期的变量进行常量初始化；它也可以用于声明带 `static` 或 `thread_local` 的局部变量。变量初始化后仍然可以修改：

```cpp
#include <array>

// 编译时初始化
constexpr int compute(int v) { return v * v * v; }
constinit int global = compute(10);

// 错误：constinit 变量不能依赖运行时初始化
// constinit int another = global;

int main() {
    global = 100; // 允许在运行时修改

    // 错误：constinit 变量不是常量，不能用作数组大小
    // std::array<int, global> arr;

    std::cout << "Global value: " << global << std::endl;
    return 0;
}
```

它能避免该变量的动态初始化顺序问题，但不替代对后续并发访问的同步。示例中还需要包含 `<iostream>` 才能使用 `std::cout` 和 `std::endl`。
