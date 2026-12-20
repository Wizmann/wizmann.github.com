---
title: "CPU缓存一致性与内存一致性（第一部分-MESI协议）"
date: 2024-03-18T23:21:35+08:00
slug: "cache-coherence-and-memory-order"
tags:
  - "cpp"
  - "memory-barrier"
  - "multithread"
  - "thread"
  - "MESI"
aliases:
  - "/cache-coherence-and-memory-order.html"
---

在对称多处理系统（SMP）中，同一个内存位置可能同时存在于多个 CPU 的缓存里。一个核心修改数据之后，其他核心如何看到这次修改？缓存一致性协议就是为了解决这个问题。

## 缓存一致性

缓存一致性要处理两个问题：写传播（Write Propagation）和事务串行化（Transaction Serialization）。前者要求一个核心的写入能传播给其他核心；后者要求各核心对写入顺序有一致的观察。这样，即使多个 CPU 并发修改同一份数据，也可以维护一致的数据视图。

## MESI 协议

MESI 使用四种状态管理缓存行：

- 独占（Exclusive, E）：缓存行只存在于当前缓存中，数据与主存一致。其他缓存读取时转为共享，当前缓存写入时转为修改状态。
- 共享（Shared, S）：其他缓存也可能持有这个干净的缓存行，可以随时丢弃。
- 修改（Modified, M）：缓存行是脏的，与主存中的值不同。其他核心读取时，需要先回写主存，再转为共享状态。
- 无效（Invalid, I）：缓存行无效，可用于填充其他数据。

> AMD 的 MOESI 和 Intel 的 MESIF 都是 MESI 的变种，这里不展开。

核心要修改共享数据时，需要通过 RFO（Read For Ownership）获取缓存行的所有权，并使其他核心的副本失效。修改后的数据可以推迟写回，减少访问主存的次数。

### 状态转移

![](https://raw.githubusercontent.com/Wizmann/assets/master/wizmann-pic/24-03-31/1711876193915_Diagrama_MESI.gif)

- I 到 E：CPU 读取一个无效缓存行，且其他缓存没有副本时，从主存加载并转为独占。
- I 到 S：CPU 读取一个无效缓存行，且其他缓存已有副本时，转为共享。
- I 到 M / S 到 M：CPU 要写入处于无效或共享状态的缓存行时，先发出 RFO / 失效请求使其他副本失效，写入后转为修改状态。
- E 到 M：CPU 写入独占行后，不需要通知其他核心，直接转为修改状态。
- M 到 S：其他 CPU 请求读取修改状态的缓存行时，当前 CPU 回写数据并转为共享。
- 任意状态到 I：收到其他 CPU 的失效请求后，对应的缓存行被标记为无效。这通常发生在其他 CPU 要写入同一缓存行时。

可以用这个[模拟器](https://www.scss.tcd.ie/Jeremy.Jones/VivioJS/caches/MESI.htm)观察各状态的变化。

## Store Buffer 和 Invalidation Queue

CPU 核心写入时可能需要先发出 RFO，等待其他核心回复确认（ACK）。如果一直等到回复才执行后续操作，会浪费不少时间。

Store Buffer 将写操作暂存起来，让核心在等待 ACK 时继续执行其他工作。收到 ACK 后，写入再从 Store Buffer 进入缓存。

类似地，Invalidation Queue 用来暂存收到的失效请求。核心可以先回复 ACK，稍后再处理队列中的请求，减少发起方的等待时间。

## 一些需要注意的问题

### False Sharing

CPU 以 Cache Line 为单位加载数据，通常是 64B。假设变量 a 和 b 在同一个 Cache Line 中，CPU0 修改 a，CPU1 只读取 b。即使 CPU1 不关心 a，CPU0 的写入仍会使 CPU1 的整条缓存行失效，CPU1 之后需要重新加载它。这就是 False Sharing。

一个常用的解决方法是在变量之间填充字节，让它们分别占用 Cache Line。

### RMW 操作

比较并交换（CAS）和原子加（ADD）都是读-改-写（RMW）操作，需要作为一个原子操作执行。如果只分别进行读和写，其他核心可能在两步之间修改数据。

MESI 管理缓存行的一致性，并不单独保证整个 RMW 操作的原子性。x86 使用带 `LOCK` 的操作保证原子性，通过锁定相关缓存行，防止操作完成之前受到其他处理器的干扰。

### 缓冲带来的顺序问题

Store Buffer 延迟写入，其他核心在写入传播之前可能读到旧值。它还会影响其他核心观察到的内存操作顺序，使结果与程序中写下的顺序不同。

Invalidation Queue 也有类似的顺序问题：核心确认收到失效请求后，可能延迟处理该请求，在这段时间内继续使用旧数据，而其他核心已经修改了对应位置。下一篇会继续讨论内存操作的顺序。

## 参考链接

- [MESI协议](https://zh.wikipedia.org/wiki/MESI%E5%8D%8F%E8%AE%AE)
- [Go 内存一致性模型](https://github.com/LeoYang90/Golang-Internal-Notes/blob/master/Go%20%E5%86%85%E5%AD%98%E4%B8%80%E8%87%B4%E6%80%A7%E6%A8%A1%E5%9E%8B.md#go-%E5%86%85%E5%AD%98%E4%B8%80%E8%87%B4%E6%80%A7%E6%A8%A1%E5%9E%8B)
- [12 张图看懂 CPU 缓存一致性与 MESI 协议，真的一致吗？](https://juejin.cn/post/7158395475362578462)
- [Cache一致性和内存一致性](https://wudaijun.com/2019/04/cache-coherence-and-memory-consistency/)
- [CPU缓存架构到内存屏障](https://blog.chongsheng.art/post/golang/cpu-cache-memory-barrier/)
