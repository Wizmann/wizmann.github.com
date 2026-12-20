---
title: "实现一个无锁消息队列（续与勘误）"
date: 2024-04-14T00:00:00+08:00
slug: "implement-non-blocking-queue-2"
tags:
  - "multi-thread"
  - "cas"
  - "cmpxchg"
  - "non-blocking"
  - "wait-free"
aliases:
  - "/implement-non-blocking-queue-2.html"
---

这篇文章是对[实现一个无锁消息队列](https://wizmann.top/implement-non-blocking-queue.html)的补充，主要参考 [Implementing Lock-Free Queue](https://people.cs.pitt.edu/~jacklange/teaching/cs2510-f17/implementing_lock_free.pdf)（下称原论文）。

## 前一篇的问题

前一篇中的队列实现忽略了非阻塞性：如果一个插入操作被阻塞，其他插入操作都会陷入忙等待。它与 [A simple and correct shared-queue algorithm using Compare-and-Swap](https://dl.acm.org/doi/pdf/10.5555/110382.110466) 中的实现基本一致。

前一篇还质疑过其他实现的 ABA 问题。这个问题与 Compare&Swap 操作有关，需要通过特定的实现来规避。

## 理论基础

目标是实现一个支持并发 enqueue/dequeue 的队列。对于并发数据结构，原论文讨论了非阻塞性（non-blocking / lock-free）和无等待性（wait-free）：前者保证系统整体能持续推进——即使部分线程因 CPU 调度等原因被延迟或挂起，至少有一个线程能在有限步内完成操作；后者要求更强，保证**每一个**线程都能在有限步内完成，不会遭受饥饿。基于锁的数据结构不满足这些要求，因为持锁线程可能无限期地阻塞其他操作。

另一个需要考虑的性质是线性一致性（Linearizability）：非并发操作按照逻辑顺序执行，并发操作则可以按任意顺序执行，以保证操作的正确性。

实现中用到的 Fetch&Add 和 Compare&Swap 都是常见的原子操作，这里不展开。

## 基于链表和数组的实现

链表和数组两种无锁队列的实现，这里暂略，参见原论文和[无锁队列的实现](https://coolshell.cn/articles/8239.html)。

## ABA 问题

Compare&Swap 保证值修改的原子性，但指针的值相同，不代表它指向的内存内容没有变化。旧内存释放后，新申请的内存可能恰好使用同一个地址。对于 Compare&Swap 来说，两次看到的地址相同，但它们在逻辑上已经是不同的对象。

一种解决办法是为指针加入引用计数（ref count），确保内存仍可能被访问时不会被释放或重用。

## 性能对比

上面提到的 [A simple and correct shared-queue algorithm using Compare-and-Swap](https://dl.acm.org/doi/pdf/10.5555/110382.110466) 缺少非阻塞性，但它的性能与原论文中的实现十分接近。非阻塞实现则可以避免线程意外停止或延迟带来的影响。

这里有个疑问：差异是否会主要体现在 P99 latency 上？

## 参考链接

- [Implementing Lock-Free Queue](https://people.cs.pitt.edu/~jacklange/teaching/cs2510-f17/implementing_lock_free.pdf)
- [A simple and correct shared-queue algorithm using Compare-and-Swap](https://dl.acm.org/doi/pdf/10.5555/110382.110466)
- [Concurrency – Correctness of Concurrent Objects](https://cs.nyu.edu/~wies/teaching/cso-fa19/class27_concurrency.pdf)

## 后续

- [Simple, Fast, and Practical Non-Blocking and Blocking Concurrent Queue Algorithms](https://www.cs.rochester.edu/~scott/papers/1996_PODC_queues.pdf)
- [C++ 单生产者&单消费者 无锁队列](https://zhuanlan.zhihu.com/p/690872647)
- [Single Producer Single Consumer Lock-free FIFO From the Ground Up - Charles Frasch - CppCon 2023](https://www.youtube.com/watch?v=K3P_Lmq6pw0&ab_channel=CppCon)
