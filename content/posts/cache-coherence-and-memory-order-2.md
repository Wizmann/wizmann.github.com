---
title: "CPU缓存一致性与内存一致性（第二部分-内存一致性）"
date: 2024-09-01T00:24:00+08:00
slug: "cache-coherence-and-memory-order-2"
tags:
  - "cpp"
  - "memory-barrier"
  - "multithread"
  - "litmus"
  - "herd7"
aliases:
  - "/cache-coherence-and-memory-order-2.html"
---

## 缓存一致性与内存一致性

上一篇介绍了 MESI 等缓存一致性协议。它关注多个处理器如何维护同一内存位置的副本；这里要讨论的内存一致性，则关注不同内存位置的读写顺序。即使各个地址分别满足缓存一致性，不同核心观察多个地址的顺序仍可能和代码中的顺序不同。

## 程序顺序和内存顺序

程序顺序（Program Order, PO）是代码中写下的操作顺序。内存顺序（Memory Order, MO）描述处理器观察这些操作的顺序。两者不一定相同：编译器可能为了优化而重排指令，CPU 的执行和核心之间的交互也可能影响其他观察者看到的顺序。

单线程中，这些优化通常对程序员透明，执行结果仍符合顺序执行的预期。到了多线程环境，不同核心可能观察到不同的顺序，因此需要同步操作约束共享数据的访问。

## 几种一致性模型

### 顺序一致性（Sequential Consistency, SC）

Leslie Lamport 在 1979 年的论文中给出了顺序一致性的定义：执行结果应当与所有处理器的操作按某种顺序依次执行的结果相同，而且每个处理器的操作在该顺序中仍保持各自的程序顺序。

按这个模型观察，Load 和 Store 的四种组合（读读、读写、写写、写读）都保持程序顺序。它提供很强的顺序保证，但限制重排也可能带来性能代价。

### 处理器一致性（Processor Consistency, PC）

处理器一致性放宽了写读顺序。处理器可以从 Store Buffer 中读取自己尚未写入缓存的值，而其他处理器还看不到这个值。x86-64 的 Total Store Order（TSO）是这里讨论的一种较强的模型，它允许部分重排以提高性能。

### 弱一致性（Weak Consistency, WC）

弱一致性进一步放宽了读读、读写、写写和写读的顺序约束，需要程序员在合适的位置添加同步操作。其约束包括：

- 对全局同步变量的访问是顺序一致的。
- 执行同步操作之前，先前的数据访问必须完成。
- 执行普通数据访问之前，先前的同步操作必须完成。

### 释放一致性（Release Consistency, RC）

释放一致性在弱一致性的基础上引入 acquire 和 release 原语。acquire 后面的读写不能被重排到它之前，release 前面的读写不能被重排到它之后，可用于协调共享数据的访问。

![](https://raw.githubusercontent.com/Wizmann/assets/38b192183bdefe1e658707d505a5263f12e4ba34/wizmann-pic/image_1724584827296_0.png)

不同模型对操作顺序的约束不同，使用时需要结合目标平台和程序的同步需求来考虑。

## 四种内存乱序

### LoadLoad

后一个读取可能在前一个读取完成之前开始，或者两个读取的完成顺序与发起顺序不同。其他线程因此可能观察到与代码顺序不同的结果。

### LoadStore

写入可能在前面的读取完成之前开始，即写操作可能“超越”读操作。多线程程序如果依赖这两个操作的顺序，需要通过同步加以约束。

### StoreLoad

读取可能在前面的写入完成之前开始，从而读到其他线程的旧值。处理器也可能读取到一个在程序顺序中位于读操作之后的写入结果。下面的 x86-TSO 例子会演示 StoreLoad 对观察结果的影响。

### StoreStore

两个连续写入的完成顺序可能与发起顺序不同。后一个写入可能先于前一个写入被其他处理器观察到。

处理器和编程语言提供内存屏障或内存顺序，用来约束这些操作在其他线程看来可以出现的顺序。无锁数据结构尤其需要仔细检查这些约束。

## 使用 Litmus 分析 x86-TSO

[Litmus 工具](https://developer.arm.com/herd7)可以在线使用，也可以安装到本地。下面用一个例子检查 x86-TSO 允许出现的结果。

### x86 Total Store Order

![](https://raw.githubusercontent.com/Wizmann/assets/master/wizmann-pic/24-09-01/1725159498577_mem-tso_1723970692408_0.png)

Store Buffer 暂存写操作，使处理器不必等写入完成就能继续执行。处理器可以从自己的 Store Buffer 读取尚未提交的值，而其他处理器暂时看不到该值。对于 x86-TSO，这里列出几条顺序规则：

- 写操作按程序顺序从 Store Buffer 刷出并对其他处理器可见（保持 StoreStore 顺序）；在刷新之前，其他处理器看不到它们。
- 处理器可以从自己的 Store Buffer 中读到自己最新的写入（Store Forwarding）。
- 保证 LoadLoad、LoadStore 和 StoreStore 顺序，但**允许 StoreLoad 重排**：对不同地址的读操作可以越过前面仍在 Store Buffer 中的写操作提前执行。

### StoreLoad 例子

```litmus
X86 SB
{ x = 0; y = 0; }

P0          | P1          ;
MOV [y],$1  | MOV [x],$1  ;
MOV EAX,[x] | MOV EAX,[y] ;
exists
(0:EAX=0 /\ 1:EAX=0)
```

两个位置 `x`、`y` 初始为零。P0 写 `y` 再读 `x`，P1 写 `x` 再读 `y`。工具给出四种结果。

#### 结果 1

![](https://raw.githubusercontent.com/Wizmann/assets/master/wizmann-pic/24-09-01/1725159921512_graph3_1725095884015_0.png)

这个结果可以按各处理器的程序顺序解释。图中的 po 是 Program Order，表示程序顺序；rf 是 Reads-From，表示读操作读自哪个写操作。

#### 结果 2 和结果 3

![](https://raw.githubusercontent.com/Wizmann/assets/master/wizmann-pic/24-09-01/1725160079968_graph1_1725098202554_0.png)
![](https://raw.githubusercontent.com/Wizmann/assets/master/wizmann-pic/24-09-01/1725160089725_graph2_1725098310293_0.png)

两个结果是对称的。图中的 fr（From-Read）表示读操作读到的值随后被另一个写操作覆盖。对应的观察结果可能来自不同线程的执行顺序，也可能涉及内存模型允许的顺序。

#### 结果 4

![](https://raw.githubusercontent.com/Wizmann/assets/master/wizmann-pic/24-09-01/1725160171251_graph0_1725099005660_0.png)

两个线程都读到初始值零。每个线程的读操作看起来都越过了自己的写操作，这是 StoreLoad 乱序带来的结果。

### 使用 MFENCE

在两个操作之间插入 MFENCE，可以约束屏障前后的内存操作顺序。对于这个例子，它使屏障前的写入对其他线程可见后，再进行屏障后的读取：

```litmus
X86 SB
{ x = 0; y = 0; }

P0          | P1          ;
MOV [y],$1  | MOV [x],$1  ;
MFENCE      | MFENCE      ;
MOV EAX,[x] | MOV EAX,[y] ;
exists
(0:EAX=0 /\ 1:EAX=0)
```

加入 MFENCE 后，结果 1 到结果 3 仍然可能出现，但两个线程都读到零的结果 4 不再出现。

## 接下来

下一篇会介绍 C++ 的内存顺序模型，并分析更复杂的内存乱序问题。

## References

- [硬件内存模型](https://colobu.com/2021/06/30/hwmm/)
- [RISC-V体系结构编程与实践](https://book.douban.com/subject/36240082/)
- [How to Make a Multiprocessor Computer That Correctly Executes Multiprocess Programs](https://www.microsoft.com/en-us/research/publication/make-multiprocessor-computer-correctly-executes-multiprocess-programs/)
- [Memory access buffering in multiprocessors](https://dl.acm.org/doi/10.1145/285930.285991)
- [Litmus: Running Tests Against Hardware](https://www.cl.cam.ac.uk/~pes20/weakmemory/tacas11.pdf)
- [Herd7 Simulator](https://developer.arm.com/herd7)
- [Memory Model Simulation Tool - Herd7](https://github.com/0voice/dpdk_engineer_manual/blob/main/%E5%A4%A7%E4%BC%9APPT/NA%202021-Memory%20Model%20Simulation%20Tool%20-%20Herd7.pdf)
- [A working example of how to use the herd7 Memory Model Tool](https://community.arm.com/arm-community-blogs/b/architectures-and-processors-blog/posts/how-to-use-the-memory-model-tool#intuitively)
