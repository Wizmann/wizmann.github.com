---
title: "动手实现智能指针 （上篇） - C++ for the Antiquated（之四）"
date: 2025-01-21T00:00:00+08:00
slug: "std-smart-ptrs-cpp-for-the-antiquated-4"
tags:
  - "cpp"
  - "modern cpp"
aliases:
  - "/std-smart-ptrs-cpp-for-the-antiquated-4.html"
---

`shared_ptr` 和 `weak_ptr` 在 C++11 之前就有 Boost 版本。它们把共享对象的生命周期交给引用计数管理，省去了不少手工释放的工作，不过循环引用和多线程访问仍然需要自己考虑。

## `shared_ptr` 的控制块

多个 `shared_ptr` 可以共享同一个对象。当最后一个强引用释放时，对象就可以销毁。计数通常放在独立的 control block 中，不需要在被管理的类型里嵌入计数器，这是一种非侵入式的实现。

先看一个只管理强引用的简化控制块：

```cpp
template <typename T>
class control_block {
public:
    control_block(T* ptr)
        : ref_count(1), obj(ptr) {}

    // 增加引用计数
    void add_ref() { ++ref_count; }

    // 减少引用计数
    void release_ref() {
        if (--ref_count == 0) {
            delete obj;  // 删除对象
            delete this; // 删除控制块
        }
    }

    T* get() { return obj; }

private:
    std::atomic<int> ref_count;    // 引用计数
    T* obj;                        // 实际对象
};
```

复制智能指针时增加计数，析构时减少计数：

```cpp
template <typename T>
class my_shared_ptr {
private:
    T* ptr;
    control_block<T>* ctrl_block;

public:
    explicit my_shared_ptr(T* p = nullptr) 
        : ptr(p), ctrl_block(new control_block<T>(p)) {}

    // 拷贝构造函数
    my_shared_ptr(const my_shared_ptr& other) 
        : ptr(other.ptr), ctrl_block(other.ctrl_block) {
        if (ctrl_block) {
            ctrl_block->add_ref();
        }
    }

    // 析构函数
    ~my_shared_ptr() {
        if (ctrl_block) {
            ctrl_block->release_ref();
        }
    }

    T* operator->() { return ptr; }
    T& operator*() { return *ptr; }
};
```

这只是演示引用计数的框架，还缺少拷贝赋值、移动、异常安全等细节。例如默认生成的拷贝赋值不会增加引用计数，直接使用会造成生命周期错误；控制块分配失败时还需要处理传入指针的所有权。

## `weak_ptr` 与循环引用

如果两个对象各用 `shared_ptr` 持有对方，即使外部引用已经释放，它们的强引用计数仍不会归零。把其中一侧改成 `weak_ptr`，就可以打破这个循环。

`weak_ptr` 不增加强引用计数。对象销毁后，弱引用进入 expired 状态，但控制块需要保留到弱引用也释放为止。访问对象前调用 `lock()`，它会尝试取得强引用；对象已经销毁时则返回空的 `shared_ptr`。

下面为控制块增加弱引用计数：

```cpp
template <typename T>
class control_block {
public:
    control_block(T* ptr)
        : ref_count(1), weak_count(1), obj(ptr) {}

    // 增加引用计数
    void add_ref() { ++ref_count; }
    
    // 增加引用计数
    bool lock() { 
        int prev = ref_count.load();  // 使用加载当前值，避免重复读取
        while (prev > 0 && !ref_count.compare_exchange_weak(prev, prev + 1)) {
            prev = ref_count.load();   // 如果失败，重新加载当前值
        }
        return prev > 0;  // 如果 prev > 0，表示锁定成功
    }

    // 减少引用计数
    void release_ref() {
        if (--ref_count == 0) {
            delete obj;  // 删除对象
            release_control_block(); // 尝试删除控制块
        }
    }

    // 增加弱引用计数
    void add_weak_ref() { ++weak_count; }

    // 减少弱引用计数
    void release_weak_ref() {
        if (weak_count.fetch_sub(1) == 1) {
            delete this; // 删除控制块
        }
    }

    T* get() { return obj; }

private:
    // 删除控制块，只有在弱引用计数为0时才删除控制块
    void release_control_block() {
        if (weak_count == 0) {
            delete this; // 删除控制块
        }
    }

    std::atomic<int> ref_count;    // 强引用计数
    std::atomic<int> weak_count;   // 弱引用计数
    T* obj;                        // 实际对象
};
```

`lock()` 使用 CAS，避免强引用已经归零后又把它增加起来。这里的控制块仍有缺陷：`weak_count` 初始值为 1，最后一个强引用释放时却没有减掉这份计数，会导致控制块泄漏。

下面是配套的 `weak_ptr` 框架：

```cpp
template <typename T>
class my_weak_ptr {
public:
    my_weak_ptr() : ctrl_block(nullptr) {}

    // 从 shared_ptr 构造 my_weak_ptr
    my_weak_ptr(const std::shared_ptr<T>& shared)
        : ctrl_block(shared.ctrl_block) {
        ctrl_block->add_weak_ref();
    }

    ~my_weak_ptr() {
        if (ctrl_block) {
            ctrl_block->release_weak_ref();
        }
    }

    // 尝试获取指向对象的 shared_ptr
    std::shared_ptr<T> lock() {
        return std::shared_ptr<T>(*this);
    }

private:
    control_block<T>* ctrl_block; // 控制块
};

template <typename T>
class my_shared_ptr {
private:
    T* ptr;
    control_block<T>* ctrl_block;
public:
    // ...
    my_shared_ptr(const my_weak_ptr<T>& weak_ptr) {
        if (weak_ptr.ctrl_block && weak_ptr.ctrl_block->lock()) {
            ptr = weak_ptr.ptr;
            ctrl_block = weak_ptr.ctrl_block();
        } else {
            throw exception("bad weak ptr");
        }
    }
    // ...
};
```

这段代码只是示意，不能直接编译：它混用了标准库和自定义指针，访问了不存在或不可访问的成员，也没有实现弱引用的复制管理。实际实现需要同时处理这些问题和异常安全。

## 原子操作与内存序

控制块的引用计数需要处理多个线程分别持有指针的情况。`std::atomic<int>` 的自增、自减等操作默认使用 `memory_order_seq_cst`；选择较弱的内存序可以减少不必要的约束，但必须先证明对象的发布和销毁仍然安全。原子引用计数也不意味着可以无同步地并发修改同一个 `shared_ptr` 对象，或并发读写它所指的普通数据。

### `memory_order_relaxed`

`relaxed` 保证原子操作和该原子对象的修改顺序，但不为其他数据建立线程间同步关系。例如，一个与其他数据没有依赖的统计计数器可以这样增加：

```cpp
std::atomic<int> counter{0};
counter.fetch_add(1, std::memory_order_relaxed);  // 仅保证原子性，不保证可见性
```

`fetch_add` 不会丢失并发的自增。代码注释里的“不保证可见性”应理解为不提供其他数据的同步保证，而不是说其他线程永远无法读到计数变化。

### `memory_order_acquire` 与 `memory_order_release`

一对 release 和 acquire 可以用于发布数据：当 acquire 读取到了相应 release 写入的值（或其 release sequence 中的值）时，两者建立同步关系，release 之前的写入对 acquire 之后的操作可见。

```cpp
std::atomic<int> flag{0};
int data = 0;

void producer() {
  data = 42;
  flag.store(1, std::memory_order_release);  // 让消费者可以看到 data=42
}

void consumer() {
  while (flag.load(std::memory_order_acquire) != 1);  // 确保 data=42 可见
  std::cout << data << std::endl;  // 确保 data 的修改对本线程可见
}
```

这里消费者读到 `flag == 1` 后，才能安全地读取生产者写入的 `data`。单独使用 acquire 或 release 并不会自动与任意线程建立同步。

### `memory_order_acq_rel`

读改写操作可以同时使用 acquire 和 release 语义，例如：

```cpp
std::atomic<int> value{0};
value.fetch_add(1, std::memory_order_acq_rel);  // 读写都保证可见性
```

它既可以获取与之同步的先前写入，也可以向后续匹配的 acquire 发布之前的写入。具体可见性仍取决于各操作之间是否满足同步条件。

### `memory_order_seq_cst`

`seq_cst` 是默认内存序。顺序一致的原子操作参与一个与规则相符的单一全序，比单独的 acquire/release 提供更强的顺序约束；这个全序并不意味着程序中所有普通读写都自动获得同步。

### 调整控制块的内存序

下面的版本使用 `relaxed` 增加计数，在释放最后一个引用时使用 `acq_rel`，并在尝试取得强引用时使用 acquire：

```cpp
#include <atomic>

template <typename T>
class control_block {
public:
    control_block(T* ptr)
        : ref_count(1), weak_count(1), obj(ptr) {}

    // 增加引用计数
    void add_ref() {
        ref_count.fetch_add(1, std::memory_order_relaxed);
    }
    
    // 尝试增加强引用计数（仅当对象仍然存活时）
    bool lock() { 
        int prev = ref_count.load(std::memory_order_acquire);
        while (prev > 0) {
            if (ref_count.compare_exchange_weak(prev, prev + 1, 
                std::memory_order_acquire, std::memory_order_relaxed)) {
                return true; // 成功锁定
            }
        }
        return false; // 对象已被释放
    }

    // 释放强引用
    void release_ref() {
        if (ref_count.fetch_sub(1, std::memory_order_acq_rel) == 1) {
            delete obj;  // 删除对象
            release_control_block(); // 尝试删除控制块
        }
    }

    // 增加弱引用计数
    void add_weak_ref() {
        weak_count.fetch_add(1, std::memory_order_relaxed);
    }

    // 释放弱引用计数
    void release_weak_ref() {
        if (weak_count.fetch_sub(1, std::memory_order_acq_rel) == 1) {
            delete this; // 删除控制块
        }
    }

    T* get() { return obj; }

private:
    // 删除控制块，仅当弱引用计数也归零时
    void release_control_block() {
        if (weak_count.fetch_sub(1, std::memory_order_acq_rel) == 1) {
            delete this; // 删除控制块
        }
    }

    std::atomic<int> ref_count;    // 强引用计数
    std::atomic<int> weak_count;   // 弱引用计数
    T* obj;                        // 实际对象
};

```

与前一个版本不同，这里最后一个强引用会减去控制块持有的那份弱计数。完整实现仍需要结合指针对象的构造、复制和发布方式检查整个生命周期，单看控制块并不足以证明线程安全。

## 参考

* [C++内存管理：shared_ptr/weak_ptr源码](https://zhuanlan.zhihu.com/p/532215950)
* [当析构函数遇到多线程 ── C++ 中线程安全的对象回调](https://www.cnblogs.com/Solstice/archive/2010/02/10/dtor_meets_threads.html)
* [程序员的自我修养（⑫）：C++ 的内存顺序](https://liam.page/2021/12/11/memory-order-cpp-02/)
