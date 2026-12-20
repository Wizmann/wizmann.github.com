---
title: "C++ 的 `volatile`：它到底管啥、不管啥"
date: 2025-10-01T09:00:00+08:00
slug: "volatile-in-cpp-cppcon-2024-notes"
tags:
  - "C++"
  - "volatile"
  - "编译器优化"
  - "并发"
  - "内存模型"
  - "CppCon2024"
aliases:
  - "/volatile-in-cpp-cppcon-2024-notes.html"
---

> CppCon 2024 — What Volatile Means (and Doesn’t Mean), Ben Saks
> ([video][1], [slides][2])

`volatile` 在 C++ 里经常被拿来处理多线程，但它并不提供线程同步。Ben Saks 在 CppCon 2024 的演讲中，用硬件寄存器访问解释了它的用途和限制。

## 为什么需要 `volatile`

嵌入式设备常用内存映射寄存器和 CPU 通信。写一个控制寄存器可能触发硬件动作，读状态寄存器可能改变标志位；同一个地址的值也可能在程序控制之外变化。编译器如果把它当作普通内存，就可能省略程序实际需要的访问。

例如下面的 UART 发送代码没有使用 `volatile`：

```cpp
std::uint32_t &USTAT0  = *reinterpret_cast<std::uint32_t *>(0x03FFD008);
std::uint32_t &UTXBUF0 = *reinterpret_cast<std::uint32_t *>(0x03FFD00C);

while ((USTAT0 & TBE) == 0) { }
UTXBUF0 = '\r';
while ((USTAT0 & TBE) == 0) { }
UTXBUF0 = '\n';
```

代码希望等待发送缓冲区空闲，再依次发送 `\r` 和 `\n`。但优化器看不到硬件的行为：空循环中的条件可能被认为不变，第二次状态检查可能被省略，两次相邻写入也可能被合并。结果可能卡在循环中，或者丢失一次写入。

## 寄存器访问

将寄存器所指的对象声明为 `volatile`，可以告诉编译器这些访问需要按实现对 volatile 的规定处理：

```cpp
std::uint32_t volatile &USTAT0 =
    *reinterpret_cast<std::uint32_t *>(0x03FFD008);
std::uint32_t volatile &UTXBUF0 =
    *reinterpret_cast<std::uint32_t *>(0x03FFD00C);
```

在适用于该硬件的实现上，这样可以让 busy wait 反复读取状态寄存器，并保留对发送缓冲区的写入。C++ 对什么构成 volatile 访问有实现定义的部分，具体还要参考编译器和平台的文档。

声明时要区分指针本身和它指向的对象。寄存器访问一般需要修饰后者。按照 East const / East volatile 的写法，可以把修饰符放在所修饰类型的右侧。例如下面是 N 个指向 volatile `uint32_t` 的 const 指针：

```cpp
uint32_t volatile *const x[N];
```

## `volatile` 与线程同步

`volatile` 对访问的约束不等于线程间同步，也不保证普通对象的访问按我们希望的顺序对其他线程可见。例如：

```cpp
bool volatile buffer_ready;
char buffer[BUF_SIZE];

void buffer_init() {
    for (int i = 0; i < BUF_SIZE; ++i)
        buffer[i] = 0;

    buffer_ready = true;
}
```

即使 `buffer_ready` 是 `volatile`，它也不能安全发布 `buffer`。这里多个线程并发访问这些对象时可能产生数据竞争，程序行为未定义。线程通信应使用 `std::atomic`、mutex、condition variable 等同步机制，并根据需要选择合适的内存序。

`volatile` 也不提供原子性。自增或复合赋值可能包含多次机器访问，普通读写也没有仅由 `volatile` 提供的原子保证。访问硬件寄存器时还需要考虑设备要求的访问宽度、顺序及平台提供的内存屏障，不能只靠这个关键字推断硬件行为。

对硬件会改变、软件只读的状态寄存器，可以使用 `const volatile`：

```cpp
std::uint32_t const volatile &USTAT0 =
    *reinterpret_cast<std::uint32_t *>(0x03FFD008);
```

## 编译器问题

Eide 和 Regehr 在 EMSOFT 2008 的研究中发现，多款编译器曾错误优化 volatile 访问，新版本也未必错误更少。遇到具体工具链问题时，可以考虑局部降低优化级别、更换编译器版本，或者用非内联函数包装读写：

```cpp
int vol_read_int(int volatile &v) { return v; }
int volatile &vol_id_int(int volatile &v) { return v; }
```

最后一种方法需要确认函数确实没有被内联，以及链接时优化等设置不会消除预期的边界。它是针对具体编译器问题的处理办法，不能代替线程同步。

[1]: https://www.youtube.com/watch?v=GeblxEQIPFM&list=PLHTh1InhhwT6U7t1yP2K8AtTEKmcM3XU_&index=2&t=2s
[2]: https://github.com/CppCon/CppCon2024/blob/main/Presentations/What_Volatile_Means_(and_Doesn't_Mean).pdf
