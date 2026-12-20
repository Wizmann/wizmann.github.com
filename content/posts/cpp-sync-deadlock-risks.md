---
title: "理解 C++ 同步原语的死锁风险"
date: 2025-06-22T10:00:00+08:00
lastmod: 2025-06-22T10:00:00+08:00
slug: "cpp-sync-deadlock-risks"
tags:
  - "C++"
  - "并发编程"
  - "死锁"
  - "多线程"
  - "mutex"
  - "condition_variable"
  - "semaphore"
aliases:
  - "/cpp-sync-deadlock-risks.html"
---

多线程程序卡住时，锁的获取顺序、条件变量的通知时机和信号量的计数都可能是原因。下面记录几个使用 C++ 同步原语时容易遇到的问题。

## std::mutex

### 多个 mutex 的加锁顺序

```cpp
// Thread A
std::lock_guard<std::mutex> lock1(mutex1);
std::lock_guard<std::mutex> lock2(mutex2);
// Thread B
std::lock_guard<std::mutex> lock2(mutex2);
std::lock_guard<std::mutex> lock1(mutex1); // 死锁风险
```

两个线程按相反的顺序加锁时，可能各自拿到一把锁，再等待对方释放另一把锁。可以统一加锁顺序（例如按锁的内存地址排序），也可以在 C++17 中使用 `std::scoped_lock` 一次获取多把锁：

```cpp
std::scoped_lock lock(mutex1, mutex2);
```

### 持锁调用外部函数

```cpp
std::lock_guard<std::mutex> lock(mutex);
some_external_function();  // 如果该函数内部也尝试加锁，可能死锁
```

外部函数可能直接或间接获取同一把锁，造成死锁。如果可以，将调用移出锁的作用域。

### 递归调用

```cpp
std::mutex m;
void foo() {
    std::lock_guard<std::mutex> lock(m);
    bar();
}
void bar() {
    foo();  // 间接递归调用，重复加锁，死锁
}
```

`foo()` 持锁后调用 `bar()`，而 `bar()` 又调用了 `foo()`，于是同一个线程试图重复获取 `std::mutex`。应尽量避免递归加锁；确实需要时可以考虑 `std::recursive_mutex`，但要留意锁的持有时间和受保护的状态。

### mutex 的生命周期

```cpp
std::mutex* m = get_mutex();
std::lock_guard<std::mutex> lock(*m);  // 如果 m 已析构，行为未定义

```

如果多个线程持有 mutex 的裸指针，必须保证所有使用者结束之前对象仍然存活。可以用智能指针管理生命周期，也可以将 mutex 放在生命周期合适的静态对象或类成员中。

### 手动加锁

```cpp
m.lock();
if (error)
    return;  // 忘记解锁，死锁风险
m.unlock();
```

提前返回或抛出异常都可能跳过 `unlock()`。使用 RAII 管理锁可以避免遗漏：

```cpp
std::lock_guard<std::mutex> lock(m);
if (error)
    return;  // 安全
```

## std::recursive_mutex

```cpp
std::recursive_mutex m;
void foo() {
    std::lock_guard<std::recursive_mutex> lock(m);
    // 很长的逻辑，期间可能递归调用自身
}
```

`std::recursive_mutex` 允许同一个线程多次加锁，但如果递归调用中有很长的逻辑，其他线程仍然需要等待。能重构掉递归加锁时可以先考虑重构，只在确实需要时使用递归锁。

## std::condition_variable

### 等待条件

```cpp
cv.wait(lock);  // 如果通知早于 wait，线程会永久阻塞
```

如果通知发生在等待之前，单独调用 `wait()` 可能一直等下去。使用带谓词的版本，并结合受锁保护的条件检查，也可以处理虚假唤醒：

```cpp
cv.wait(lock, [] { return condition; });
```

### notify_one 与 notify_all

```cpp
cv.notify_one();  // 多线程等待时，可能遗漏唤醒
```

有多个线程等待时，`notify_one()` 只唤醒其中一个。需要唤醒所有等待者时可以使用 `notify_all()`；还要注意条件的修改和通知与 mutex 之间的配合，避免竞态。

### wait 前获取锁

```cpp
cv.wait(lock);  // lock 未加锁，行为未定义
```

调用 `wait()` 时需要传入已经持锁的 `std::unique_lock<std::mutex>`：

```cpp
std::unique_lock<std::mutex> lock(m);
cv.wait(lock, [] { return condition; });
```

## std::semaphore

`std::semaphore` 从 C++20 开始提供。调用 `acquire()` 会等待可用的计数，相关的 `release()` 如果没有发生，等待就可能一直持续。

```cpp
std::binary_semaphore sem(0);
sem.acquire();  // 若未调用 release，线程将永久阻塞
```

需要限制等待时间时，可以使用带超时的接口：

```cpp
if (!sem.try_acquire_for(std::chrono::seconds(2))) {
    // 超时处理逻辑
}
```

### 重复 release 超过计数上限

与 `std::condition_variable` 不同，信号量内部维护了计数：对初值为 0 的 `std::binary_semaphore` 先调用一次 `release()`、后调用 `acquire()` **不会丢失信号**，计数会从 0 变成 1，随后的 `acquire()` 会直接通过。

真正容易踩坑的是在没有对应 `acquire()` 的情况下连续多次 `release()`：

```cpp
std::binary_semaphore sem(0);

void notify() {
    sem.release();  // 计数 0 -> 1
    sem.release();  // 超过 binary_semaphore 的最大计数 1，属于未定义行为（UB）
}
```

`std::binary_semaphore` 等价于 `std::counting_semaphore<1>`，最大计数值只有 1，重复 `release()` 会违反前置条件导致未定义行为。如果需要累计多次信号，应使用 `std::counting_semaphore` 并确保更新值不超过模板参数设定的上限；如果担心对端漏发信号导致永久阻塞，可以配合超时接口：

```cpp
if (!sem.try_acquire_for(std::chrono::seconds(2))) {
    // 超时处理逻辑
}
```

### 多个等待线程

```cpp
std::binary_semaphore sem(0);
void worker() {
    sem.acquire();
    // 做一些工作
}
void notify() {
    sem.release();  // 仅释放一次，其余线程会永久等待
}
```

一次 `release()` 只提供一次获取机会。如果要让 N 个等待线程都继续，需要提供足够的计数，也可以考虑使用 `counting_semaphore` 表示资源总量。
