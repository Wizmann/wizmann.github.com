---
title: "插队还是排队：Windows 上三种 Semaphore 实现的取舍"
date: 2026-12-20T17:15:00+08:00
slug: "windows-semaphore-benchmark"
tags:
  - C++
  - Windows
  - Concurrency
  - Performance
draft: false
math: false
summary: "在 Windows 上对 Win32 Semaphore、std::mutex + condition_variable 和 C++20 std::counting_semaphore 三种 token 池实现做了压测，对比了内核交接与用户态插队在不同负载下的表现，顺带记录了尝试仿照 Go sync.Mutex 写混合实现时在 release 尾延迟上遇到的问题。"
---

关于 semaphore，有两句经常被人引用、听起来却互相矛盾的话。

一句来自 Boost.Thread 早期（2003 年修订版）的 FAQ，由原作者 William E. Kempf 署名，解释为什么把 semaphore 类从库里删掉了：

> Semaphore was removed as too error prone. The same effect can be achieved with greater safety by the combination of a mutex and a condition variable.

理由很简单：Dijkstra、Hoare、Brinch Hansen 后来都更推荐结构化的同步原语；而 semaphore 没有所有者，P 和 V 可以散落在任意线程里，漏调或者配错对的时候编译器和运行时都不会提醒。

另一句来自十六年后的 C++20。把 `std::counting_semaphore` 加进标准的提案 P1135R6 在正文里这么写：

> Semaphores ... whenever both are applicable, can be more efficient than condition variables.

一边说别用 semaphore，要用 mutex + condition_variable；一边又说只要两者都适用，semaphore 可以更高效。

光讨论概念没什么意思，不如挑一个最适合 semaphore 的具体场景，在 Windows 上直接跑一组基准看看。场景是一个固定大小的 token 池：线程拿一个 token 干活，干完还回去；再顺手测一下它的变体——定时补桶的限流器。参加对比的有三种常见实现：

1. Win32 Semaphore（`CreateSemaphore` / `WaitForSingleObject` / `ReleaseSemaphore`），传统的内核对象；
2. `std::mutex` + `std::condition_variable`，也就是 Boost FAQ 推荐的写法；
3. C++20 的 `std::counting_semaphore`。

在 Windows 上说“用 semaphore”，可能指第一种，也可能指第三种。这两者在底层实现上完全不同，这也是上面两句话听起来互相打架的原因之一。

## 结论先说

先把不同负载下的选型结论列在前面。token 池模式下每个线程既拿又还，限流器模式下消费线程只拿不还、另有一个独立线程定时补桶。除特别注明外，日常场景都是 16 线程（限流器为 15 消费线程 + 1 补桶线程）、8 个 token，表里的延迟均为 `acquire` 耗时（3 次 10 秒运行的中位数）。

| 负载 | 推荐 | `std::counting_semaphore` | `CV + mutex` | Win32 Semaphore |
| --- | --- | --- | --- | --- |
| 低压力 token 池（token 很少用完） | **std::counting_semaphore** | P50 97ns<br>P999 193ns | P50 120ns<br>P999 5.0µs | P50 426ns<br>P999 1.7µs |
| 正常压力 token 池（token 偶尔用完） | **std::counting_semaphore** | P99 2.7µs<br>P999 4.6µs | P99 6.9µs<br>P999 43.8µs | P99 25.0µs<br>P999 59.6µs |
| 高压力 token 池 | **std::counting_semaphore**<br>（只在乎 P999 和公平性时选 Win32） | P99 21.1µs<br>P999 82.4µs<br>134 万/s | P99 94.7µs<br>P999 403.5µs<br>85 万/s | P99 42.8µs<br>P999 65.3µs<br>40 万/s |
| 高压力限流器（15 消费 + 1 补桶） | **Win32 Semaphore** | P99 514µs<br>P999 774µs | P99 416µs<br>P999 643µs（`notify_one`） | P99 151µs<br>P999 206µs |
| 极端：纯抢锁 token 池（128 线程，拿完即还） | **std::counting_semaphore** | P999 8.3µs<br>951 万/s | P999 13.8ms<br>156 万/s | P999 6.0ms<br>74 万/s |
| 极端：饱和限流器（256 消费 + 1 补桶） | **Win32 Semaphore** | P999 667ms | P999 2.33s（`notify_all`，实际更差，见下文） | P999 6.7ms |

如果项目还不能用 C++20，日常负载下 `CV + mutex` 整体好于 Win32 Semaphore，不只是 P50 占优，正常压力下的 P99、P999 和吞吐也都更好。Win32 Semaphore 只在 token 长期不够用、又很在意尾延迟和公平性的场景里更有优势。

回过头看开头那两句话，其实说的是不同的事。Boost 担心的是把 semaphore 当通用同步工具容易写错；但在 token 池里，等待条件本来就是“计数大于 0”，用 CV 照样要手写一个 `count`，忘还或者多还 token 一样会出 bug，并没有多出多少安全性。C++20 讲的则是性能，而且限定了“whenever both are applicable”。按 Windows 上的实测，`std::counting_semaphore` 确实比 `CV + mutex` 快，但 Win32 Semaphore 并不占这个便宜，而 `std::counting_semaphore` 的快也是靠允许插队换来的，并不是所有指标都更好。

## 底层到底差在哪

这三种实现里，MSVC STL 的代码可以在微软开源的 `microsoft/STL` 仓库直接看到，Win32 内核对象和 `WaitOnAddress` 的细节则综合了微软官方文档、Raymond Chen 的博客以及社区逆向资料（文末附了出处）。

| 维度 | Win32 Semaphore | `std::mutex` + `condition_variable` | `std::counting_semaphore`（MSVC） |
| --- | --- | --- | --- |
| 计数存在哪 | 内核对象的计数字段 | 用户态 `int`，由 `SRWLOCK` 保护 | 用户态 `atomic<ptrdiff_t> _Counter`，另有 `_Waiting` 记录等待人数 |
| 有 token 时 acquire 做什么 | 系统调用，内核内拿对象锁、减计数 | 加锁、检查计数、减一、解锁 | 一次用户态 CAS |
| 有 token 时一轮进几次内核 | 2 | 0 | 0 |
| 没 token 时挂在哪 | 内核对象的等待链表 | CV 的等待队列 | `WaitOnAddress` 的哈希表 |
| 挂起 / 唤醒的底层机制 | 内核信号量系统调用 | 按线程 ID 挂起/唤醒（`NtWaitForAlertByThreadId` 族） | 按线程 ID 挂起/唤醒（`NtWaitForAlertByThreadId` 族） |
| 唤醒时 token 归谁 | 内核在 release 时替等待者减计数，直接交接 | 醒来重新抢锁、重查计数，可能被插队抢走 | 醒来重新 CAS，可能被插队抢走 |
| 一次放回 k 个 | 1 次系统调用，内核批量满足 k 个等待 | `notify_all` 叫醒所有人，或循环 k 次 `notify_one` | 等待人数 ≤ k 时 `notify_all`，否则 k 次 `notify_one` |
| 中间有没有锁 | 内核对象锁（持锁期间不会被抢占） | 用户态 `SRWLOCK`（持锁线程可能被调度走） | 无锁 |
| 跨进程 / 等待多对象 | 支持 | 不支持 | 不支持 |

这里最关键的区别只有一条：唤醒的时候，token 到底是“直接交接”，还是“叫醒大家自己抢”。

Win32 Semaphore 走的是交接路线。内核在 `ReleaseSemaphore` 时会遍历等待链表，对每个能满足的等待者直接替它把计数减掉，再把线程标成就绪。等待者醒来时 token 已经在手里了，新来的线程插不了队。微软文档虽然提醒“不要假设等待顺序是严格 FIFO”（内核 APC 等事件会打乱顺序），但实际跑下来大致还是先来后到。

`CV + mutex` 和 `std::counting_semaphore` 走的都是“抢”的路线。MSVC 的 `std::mutex` 底层是 `SRWLOCK`（微软文档明确写着 "neither fair nor FIFO"），`notify_one` 只是把人叫醒，醒来还得重抢锁、重查条件。`std::counting_semaphore` 更直接，干脆连锁都不用：`acquire()` 先读 `_Counter`，大于 0 就 CAS 减一，等于 0 才把 `_Waiting` 加一并调用 `WaitOnAddress`；`release(k)` 先 `fetch_add(k)`，再看 `_Waiting`，没人等就直接返回，否则用 `WakeByAddressAll` 或循环 `WakeByAddressSingle` 叫人。被叫醒的线程同样不持有任何东西，得自己重新 CAS，谁抢到算谁的。

为了把这些差异量化，我们先做了三组微基准：

1. 数系统调用：写一个小调试器在 ntdll 的几个系统调用入口下断点，扣掉空跑基线，统计每轮实际进内核的次数。
2. 唤醒延迟：等待线程已经阻塞挂起，测两个时间，分别是从开始调用 `release` 到 `release` 返回的耗时，以及从同一个起点到等待线程 `acquire` 返回的端到端耗时（20,000 轮，重复 3 次）。
3. 插队率（barge-in）：只给 1 个 token，先让线程 A 调用 `acquire` 阻塞，等 2ms 确保线程 A 已经陷入内核挂起，然后线程 B `release` 完立刻再 `acquire`，看 token 被 B 自己抢回去的比例（2,000 轮）。

| 实测项 | Win32 Semaphore | `CV + mutex` | `std::counting_semaphore` |
| --- | --- | --- | --- |
| 单线程无竞争 `acquire` P50 | 195ns | 37ns | 22ns |
| 等待线程已挂起：`release` 本身耗时（P50） | 7.3µs | 7.3µs | 7.3µs |
| 等待线程已挂起：从 `release` 开始到等待线程唤醒返回（P50 / P99） | 14.3µs / 32µs | 14.4µs / 32µs | 14.3µs / 32µs |
| 一次放回 50 个、叫醒 50 个：`release` 线程进内核次数 | **1** | 50（`notify_all`） | 50 |
| 插队率 | **0%** | 99.9% | 99.7% |

这里有两个细节很容易看岔，提前说清楚。

第一，上面那两行唤醒延迟共用同一个计时起点：

```text
开始 release          release 返回          等待者 acquire 返回
    │                     │                       │
    ├────── 7.3µs ────────┤                       │
    ├──────────────── 14.3µs ─────────────────────┤
```

也就是说，`14.3µs` 已经把 `release` 自身的 `7.3µs` 包进去了，并不是“7.3µs 之后再等 14.3µs”凑成 21.6µs。另外，这个微基准只测了“挂起之后的唤醒链路”，没有单独测线程陷入等待的开销。即便如此，结论依然很清晰：**一旦真的阻塞进内核，三者的唤醒路径成本几乎一模一样**，因为真正花大头时间的是内核发唤醒、调度器把线程放回核上运行。所谓“用户态 vs 内核态”的差距，全在快路径上；至于批量唤醒，只有 `ReleaseSemaphore(h, 50)` 是一次系统调用在内核里打包办完，`WakeAllConditionVariable` 和 `WakeByAddressAll` 都是 `release` 线程挨个发 50 次唤醒。

第二，看看最后一行插队率：0% 对 99.9% 和 99.7%。后面所有高压力场景里看到的吞吐、尾延迟和公平性分化，几乎都能追溯到这一行数字。

## 测试环境与方法

测试跑在一台 Azure 虚拟机上（大概是 `Standard_D16s_v6`）：Xeon Platinum 8573C，8 物理核 / 16 逻辑核，Windows 11（10.0.26300），MSVC 14.52，编译选项 `/O2 /std:c++20`。

业务负载分成两种典型用法。token 池（下文简写为 pool）模式下，线程拿 1 个 token，在临界区里自旋持有一段时间，归还后再空转一段设定的间隔时间再去抢下一个（实际每次间隔在设定值的 0.5～1.5 倍之间随机抖动，比如设定 10µs 就在 5～15µs 之间随机，避免所有线程步调同步）。限流器模式下，消费线程只拿不还，另有一个独立的补桶线程按固定周期把桶补满。

`CV + mutex` 采用最标准的写法：`while (count == 0) cv.wait(lk);`，pool 模式下解锁后调 `notify_one()`；限流器模式则同时测了 `notify_all()` 和循环 `notify_one()` 两个版本。

计时用 `rdtscp`，每个线程维护独立直方图，同时记录 `acquire`、`release` 以及限流器补充线程单次补桶的耗时。每个配置跑 10 秒、重复 3 次，取三次运行的中位数。整个测试分成两大块：

1. 日常场景：线程数不超过 16 个逻辑核，token 数也不超过核数（token 比核还多，就意味着有人拿着 token 却没 CPU 跑，现实里一般不会这么配）。其中 pool（8 token）分低（持有 2µs / 间隔 30µs，16 线程平均占 1 个 token）、正常（持有 5µs / 间隔 10µs，平均占 5.3 个）、高（持有 5µs / 间隔 1µs，12 线程起开始排队）三档；限流器（每 100µs 补满 8 个，15 个消费线程 + 1 个补桶线程，刚好 16 线程）的需求分别约为供给的 31%、75%、190%。
2. 极端压测：50 个 token，线程数拉到 32～256，强行制造 CPU 超订、纯抢锁和大规模惊群。

## 日常场景

先看 pool 模式，下面四张图里展示的都是 `acquire` 延迟。

![日常场景 pool：8 个 token，线程数不超过 16 个逻辑核时的 acquire 延迟](/images/windows-semaphore-benchmark/daily-pool.svg)

低压力下三家都挺轻松，排名从 P50 到 P999 也很清楚：`std::counting_semaphore` 的 P50 约 90～100ns，P999 基本在 200ns 左右；CV 的 P50 约 120ns，P999 是 0.9～5.0µs；Win32 Semaphore 每次都要进内核，P50 是 350～430ns，P999 在 1.6～2.0µs。

到了正常压力（16 线程），`CV + mutex` 和 Win32 Semaphore 之间的差距拉开了。CV 不只是 P50 更快，P99、P999、吞吐和 `release` 延迟也都比 Win32 Semaphore 好：

| 实现（正常压力 · 16 线程） | `acquire` P50 | `acquire` P99 | `acquire` P999 | `release` P50 | `release` P999 | 吞吐（ops/s） |
| --- | --- | --- | --- | --- | --- | --- |
| `std::counting_semaphore` | 98ns | 2.7µs | 4.6µs | 100ns | 1.0µs | 93.6 万 |
| `CV + mutex` | 131ns | 6.9µs | 43.8µs | 131ns | 21.6µs | 92.6 万 |
| Win32 Semaphore | 466ns | 25.0µs | 59.6µs | 438ns | 39.2µs | 82.2 万 |

进入高压力 pool（16 线程抢 8 个 token），三者开始分化：

| 实现（高压力 · 16 线程） | `acquire` P50 | `acquire` P99 | `acquire` P999 | `release` P50 | `release` P999 | 吞吐（ops/s） | 总 CPU 核 | 内核态 CPU 核 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `std::counting_semaphore` | 4.7µs | 21.1µs | 82.4µs | 209ns | 2.1µs | 134.0 万 | 15.1 | 0.07 |
| `CV + mutex` | 3.2µs | 94.7µs | 403.5µs | 972ns | 236.5µs | 84.5 万 | 14.8 | 0.32 |
| Win32 Semaphore | 24.4µs | 42.8µs | 65.3µs | 8.9µs | 37.1µs | 39.9 万 | 6.9 | 4.16 |

Win32 Semaphore 拿到了最好的 `acquire` P999（65.3µs），但吞吐掉到了 `std::counting_semaphore` 的 30%。8 个 token 每个持有 5µs，理论上限是 160 万/秒，Win32 Semaphore 只跑出了 39.9 万/秒，CPU 也只占到 6.9 个核（其中 4.16 核花在内核态里），剩下的时间都在等交接唤醒。

还有一个边界测试：16 个 token 对 16 个线程，也就是 token 永远够用，理论上谁都不会阻塞等待。三档压力下 `std::counting_semaphore` 的 `acquire` P999 都在 0.4µs 以内，Win32 Semaphore 是 1.8～5.9µs，而 `CV + mutex` 在高压力下涨到了 175.1µs（`release` P999 同样是 173.1µs）。哪怕一个线程都没进过 `cv.wait()`，16 个线程高频抢同一把 `SRWLOCK`，尾延迟一样很难看。

再看日常限流器（每 100µs 补满 8 个，15 消费 + 1 补桶）：

![日常场景限流器：每 100µs 补满 8 个 token，15 消费线程 + 1 补桶线程时的 acquire 延迟](/images/windows-semaphore-benchmark/daily-ratelimiter.svg)

低压力和正常压力下仍然是 `std::counting_semaphore` 占优（P50 约 100ns，正常压力 P999 132µs；低压力下三家在 3 次运行间的 P999 波动都有 2～4 倍，就不硬下结论了）。

到了高压力，15 个消费线程每拿到一个 token 后空转 100µs 就回来抢下一个，总需求是供给（每 100µs 8 个，即 8 万/秒）的 1.9 倍，系统彻底饱和，吞吐被钉死在约 8 万/秒。此时四种实现的 `acquire` 平均等待时间几乎完全一样，都是 **87µs**。这不是巧合，而是排队论里的 Little 定律直接算出来的：稳态下 15 个线程共享每秒 8 万次的吞吐，平均每个线程跑完一轮“排队 + 空转”的周期固定是 `15 ÷ 80,000 = 187.5µs`，扣掉每轮 100µs 的固定空转，剩下的 `87.5µs` 就必须花在排队等待上。换什么同步原语都改不了这个均值，区别只在于这 87.5µs 怎么在线程之间分摊：

| 实现（高压力限流器 · 15 消费 + 1 补桶） | `acquire` 均值 | `acquire` P50 | `acquire` P99 | `acquire` P999 | 补桶耗时 P50 |
| --- | --- | --- | --- | --- | --- |
| Win32 Semaphore | 87.6µs | 87.6µs | 151µs | 206µs | 24.7µs |
| `CV + notify_one` | 87.2µs | 72.2µs | 416µs | 643µs | 56.1µs |
| `std::counting_semaphore` | 87.2µs | 38.1µs | 514µs | 774µs | 61.2µs |
| `CV + notify_all` | 87.3µs | 22.4µs | 766µs | 1.27ms | 63.2µs |

Win32 Semaphore 让每个人排的时间差不多（P50 和均值几乎相等，都是 87.6µs）；另外几个实现允许一部分线程插队，几乎不用等，多出来的等待时间就落到其他线程头上了。

## 极端压测

接下来把线程数加到远超 16 核，看看 CPU 超订和惊群下各家怎么表现。

![极端压测：50 个 token，纯抢锁与超订场景下的 acquire 延迟](/images/windows-semaphore-benchmark/extreme-pool.svg)

纯抢锁（50 token，拿到立刻归还、归还后立刻再抢，持有和间隔都是 0）里，`std::counting_semaphore` 的优势非常明显。吞吐稳定在 890～980 万/秒，是 CV（156～287 万）的 3～6 倍、Win32 Semaphore（74～331 万）的 3～13 倍。尾延迟差距更大：

| 线程数 | 实现 | `acquire` P50 | `acquire` P999 | `release` P999 | 吞吐（ops/s） |
| --- | --- | --- | --- | --- | --- |
| 16 | `std::counting_semaphore` | 652ns | 7.8µs | 3.4µs | 974 万 |
| 16 | `CV + mutex` | 532ns | 501.8µs | 469.0µs | 168 万 |
| 16 | Win32 Semaphore | 4.8µs | 83.5µs | 92.7µs | 110 万 |
| 128 | `std::counting_semaphore` | 740ns | **8.3µs** | **3.6µs** | 951 万 |
| 128 | `CV + mutex` | 580ns | 13.8ms | 9.9ms | 156 万 |
| 128 | Win32 Semaphore | 121.3µs | 6.0ms | 766µs | 74 万 |

线程数加到 128（相对 16 个逻辑核超订 8 倍）之后，CV 和 Win32 Semaphore 的 P999 都掉进了毫秒级，`std::counting_semaphore` 还是 8.3µs。不过 16 线程以上 CV 的 P50（530～580ns）比 `std::counting_semaphore`（650～740ns）稍微快一点，原因是 `SRWLOCK` 不公平，刚放锁的线程趁着 cache line 还热容易连续拿到锁；代价就是持锁线程一旦被系统抢占，后面所有人一起等，吞吐只有 `std::counting_semaphore` 的六分之一。

顺便注意到一个现象：Win32 Semaphore 在纯抢锁里 64 线程的 P50 还是 4.9µs，到了 128 线程突然跳到 121.3µs（下面超订测试里也是在 64 到 128 线程之间从 1.7µs 跳到 98.8µs）。原因不难想：池子里有 50 个 token，64 线程时同时卡在 `acquire` 和 `release` 之间的线程大多不到 50 个，计数基本不会归零；到了 128 线程，一半左右的线程被时间片切走时手里正好拿着 token，直接把 50 个 token 耗空，内核就开始走真正的挂起和交接了。

在超订场景（50 token，持有 2µs / 间隔 2µs，32～256 线程）里，`std::counting_semaphore` 在 128 线程以内仍然全面占优（`acquire` P999 是 58.6µs，`release` P999 是 1.6µs）。但拉到 256 线程之后，它的 `acquire` P999 涨到了 22.4ms，和 CV 的 26.9ms 差不多，落后于 Win32 Semaphore 的 6.1ms，不过吞吐（311 万/秒）和 `release` P999（1.7µs）还是远高于另外两个。

最后是限流器惊群（每 1ms 补满 50 个，64～256 个消费线程不停地抢 + 1 个补桶线程），这是 Win32 Semaphore 优势最大的场景。下表里的“公平性”指 10 秒内拿到 token 最少的线程与最多的线程的次数比（1.00 表示各线程拿得一样多，0.00 表示有线程一次都没拿到）：

![极端压测：限流器惊群，每 1ms 补满 50 个 token，64 到 256 消费线程 + 1 补桶线程](/images/windows-semaphore-benchmark/extreme-ratelimiter.svg)

| 实现（惊群 · 256 消费 + 1 补桶） | `acquire` P50 | `acquire` P99 | `acquire` P999 | `acquire` 最大值 | 公平性（最少/最多） | 补桶耗时 P50 | 吞吐（ops/s） |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Win32 Semaphore | 5.01ms | 6.06ms | **6.72ms** | 14.85ms | **0.98** | 130.6µs | 49,961 |
| `CV + notify_one` | 38ns | 160ms | 375ms | 1.14s | 0.45 | 45.8µs | 49,970 |
| `std::counting_semaphore` | 22ns | 188ms | 667ms | 1.87s | 0.44 | 346.1µs | 49,920 |
| `CV + notify_all` | 38ns | 7.3ms | 2.33s | **10.47s** | **0.00** | 1.79ms | 27,831 |

> 这里有个容易看漏的测量问题：`CV + notify_all` 表里写着 `acquire` P999 是 2.33s，但这个数很可能低估了实际的饥饿程度。

用 Little 定律反算一下就能看出来。256 个消费线程没有间隔时间、一直在抢 token，稳态下 `吞吐 × acquire 平均等待` 应该接近线程数 `256`：

| 实现（256 消费线程） | 吞吐（ops/s） | 实测 `acquire` 均值 | 推算并发量（吞吐 × 均值） | 实际线程数 |
| --- | --- | --- | --- | --- |
| Win32 Semaphore | 49,961 | 5.12ms | **256.0** | 256 |
| `std::counting_semaphore` | 49,920 | 5.12ms | **255.6** | 256 |
| `CV + notify_one` | 49,970 | 5.13ms | **256.1** | 256 |
| `CV + notify_all` | 27,831 | 6.58ms | **183.2** | 256（少了约 73 个） |

前三个跟 256 对得非常准，只有 `CV + notify_all` 少了约 73 个线程的并发量（128 消费线程那一档也一样，`49,996 × 1.75ms ≈ 87.6`，少了约 40 个）。

原因在基准的统计方式：只有在 10 秒测量窗口内完成的 `acquire` 才会记进直方图，窗口结束时还卡在 `cv.wait()` 里没拿到 token 的请求根本不会被统计进去。再看同一行的另外两个数：`CV + notify_all` 的公平性是 0.00（说明 10 秒里确实有线程一次都没拿到），已完成样本里的最大等待也已经到了 10.47 秒（超过测量窗口本身）。这是典型的统计窗口截尾（right-censoring），那些等得最久的线程被挡在直方图外面，表里的均值（6.58ms）和 P999（2.33s）自然就偏乐观了。

另外，表里还有两处值得留意的数：`CV + notify_all` 在 256 消费线程时补桶耗时 P50 到了 1.79ms，超过了 1ms 的补充周期，吞吐跟着掉到 27,831（`50 / 1.79ms ≈ 27,933`，刚好对上）；而 `CV + notify_one` 补 50 个 token 的补桶耗时 P50 只有 45.8µs（P99 是 378.9µs），比 `std::counting_semaphore` 的 346µs 快，但伴随着 99% 的无效唤醒和 4.2 核的消费线程 CPU 占用。这比较符合 Windows `CONDITION_VARIABLE` 在关联 `SRWLOCK` 被占用时把等待者直接转进锁等待队列（wait morphing）的行为，省下了补桶线程的系统调用，但把开销挪到了消费线程互相争抢上。

## 把原理和数据对上

把前面这些数据串起来，主要是四件事在起作用：

1. 快路径决定低压力和正常压力。无竞争单次 `acquire` 分别是 22ns（一次 CAS）、37ns（用户态加解锁）、195ns（进内核），基本直接决定了日常低/中压力下的名次。
2. 有没有用户态锁，决定 CPU 超订时的尾延迟。`CV + mutex` 靠 `SRWLOCK` 保护 `count`，持锁线程一旦被系统切走，其他人就得等它下一个时间片，所以 16 核机器跑 32～128 线程时 P999 很快上毫秒。`std::counting_semaphore` 没有锁，一个线程在任意时刻被抢占都挡不住别人，128 线程纯抢锁 P999 还是 8.3µs。Win32 Semaphore 的内核对象锁在持有期间不会被抢占，但每次系统调用本身就要几百纳秒到几微秒，计数归零后内核态开销又大（内核态 CPU 吃到 10～15 核），吞吐起不来。
3. 交接还是抢，决定高饱和时的取舍。拿高压力 pool（16 线程、8 token、每次持有 5µs）算笔账：Win32 Semaphore 每次交接从 `release` 开始到等待者跑起来要 `14.3µs`，加上持有时间 `5µs`，一个 token 一轮大概 `19.3µs`，8 个 token 的理论吞吐是 `8 / 19.3µs ≈ 41.5 万/秒`，跟实测的 `39.9 万/秒` 差不多。交接的 14µs 里 token 闲着没人用，CPU 也只占到 6.9 核。反过来，`std::counting_semaphore` 插队率 99.7%，正在跑的线程直接复用刚放回的 token，不用等别人醒来，吞吐能到 134 万/秒，代价就是后面排队的线程可能挨饿。
4. 批量补充时，一次系统调用比循环 50 次省事得多。惊群场景里 `ReleaseSemaphore(h, 50)` 一次进内核就能满足 50 个等待者，内核态 CPU 只有 0.24 核；`std::counting_semaphore` 和 `CV + notify_all` 都要逐个唤醒、醒来再抢，CPU 占到 1.4～4.2 核，尾延迟差了两个数量级。

看数据时还有一个容易踩的坑：在饱和系统里，按“每次成功获取”算出来的 P50 天然偏向不公平的实现。抢得多的线程贡献了绝大多数样本，而且几乎不用等（惊群场景里 `std::counting_semaphore` 的 P50 只有 22ns）。这种时候单看 P50 会被误导，得把均值、P999、公平性和 Little 定律放一块看。

## 顺手看看其他语言的 semaphore

看到这里，很自然会想：能不能把两边凑到一起，平时像 `std::counting_semaphore` 一样无锁插队拿吞吐，有人等太久了再临时切成交接？

动手之前先看一圈其他语言和运行时的做法，会发现大家在 semaphore 这件事上分歧一直很大，并没有公认的标准答案。

Java 的 `java.util.concurrent.Semaphore` 基于 AQS，直接把开关交给用户：构造时自己传 `fair = false`（默认）或者 `fair = true`。非公平版允许新线程 CAS 插队换吞吐；公平版每次获取前会检查队列里是否已有等待者，按 FIFO 排队，Javadoc 里也直接写了开了公平模式高竞争下吞吐会下降。

.NET 一方面拆成了两个类，跨进程的内核版叫 `Semaphore`，进程内轻量版叫 `SemaphoreSlim`。翻一下 .NET 的 `SemaphoreSlim` 实现挺有意思：同步 `Wait()` 先短自旋，再进 `Monitor`（相当于 mutex + CV），文档明确说不保证 FIFO；异步 `WaitAsync()` 却维护了一条 FIFO 双向链表直接交接；如果同步和异步混着用，同步线程会排进异步队列再阻塞等结果。为了兼顾历史行为、同步性能和异步语义，内部逻辑已经相当复杂。

Go 的标准库 `sync` 里压根没放通用 semaphore（简单限流大家一般用带缓冲的 `chan struct{}` 顶一下），扩展库 `golang.org/x/sync/semaphore.Weighted` 用的是 `sync.Mutex` 加 FIFO `container/list` 严格按顺序发放——因为它支持一次申请多个权重，不按 FIFO 的话大请求容易被小请求饿死。至于“平时插队、超时切交接”的混合思路，最有名的是 Go 的 `sync.Mutex`：普通模式下允许抢锁，有等待者超过 1ms 没拿到就切到饥饿模式（starvation mode），解锁时直接交给队首。

Rust 的 `std::sync` 在 1.0 之前也把 `Semaphore` 删掉了，思路跟 Boost.Thread 差不多。异步生态里常用的 `tokio::sync::Semaphore` 用的是原子计数加锁保护的侵入式 FIFO 链表，明确做成了公平交接，主要也是为了保证 `acquire_many` 和基于它实现的 `RwLock` 写者不会被饿死。

从 C++、Java、.NET 到 Go、Rust，有的干脆不提供，有的拆两套，有的让用户自己选 fair，有的同步异步各搞一套，有的只在 mutex 上做混合模式。大家绕来绕去，其实都是在同一对矛盾里做取舍：让热核上的线程直接复用资源可以拉高吞吐，跨核交接给队列里的线程可以保证公平，这两头很难同时占满。

## 试着写个混合实现，结果踩了坑

既然 Go 的 `sync.Mutex` 用“普通模式 + 1ms 饥饿模式”跑得不错，我们也照这个思路在 Windows 上写了一个混合版 token 池原型，想试试在 token 池里能不能两头兼顾。

做法不复杂：快路径和 `std::counting_semaphore` 一样，不在饥饿模式且计数大于 0 时直接一次 CAS 拿走，不碰锁；慢路径用一把 `SRWLOCK` 保护一条 FIFO 等待链表，每个等待线程在自己栈上放节点并调用 `WaitOnAddress` 挂起。普通模式下 `release` 先把计数加一，有人在等就加锁找队里最早的节点唤醒，醒来自己再 CAS 抢；如果等待者醒来没抢到且已经等超了阈值，就切入饥饿模式，关闭快路径，后续 `release` 直接摘队首交接，等队列空了或者交接对象的等待时间没超阈值再切回普通模式（完整原型代码附在文末）。

这批混合实验是单独跑的，同批次把 Win32 Semaphore 和 `std::counting_semaphore` 一起重测了一遍。这里把触发模式切换的排队等待上限叫作**饥饿阈值**：混合实现默认沿用 Go `sync.Mutex` 的设定，饥饿阈值为 1ms（排队超过 1ms 还没拿到 token 就切入饥饿模式、改为直接交接）；在 256 线程超订场景里，另外加测了一组更激进的 100µs 饥饿阈值作为对照。一开始只看 `acquire` 延迟的时候，结果确实挺好看，直到把同一批测出来的 `release` 延迟画到旁边一起看（完整各场景数据见文末附录）：

![混合实现对比：acquire P999 与 release P999（同批次 3 次运行中位数，对数刻度）](/images/windows-semaphore-benchmark/hybrid-acquire-vs-release.svg)

看“超订 · 256 线程”那一组柱子就清楚了。

只看左边的 `acquire` P999，饥饿阈值 1ms 的混合实现是 1.12ms，比 Win32 Semaphore（6.46ms）和 `std::counting_semaphore`（22.7ms）都低，吞吐也保留了 `std::counting_semaphore` 的八成（243 万/秒对 305 万/秒）。可转头看右边的 `release` P999：混合实现涨到了 **19.3ms**，是 `std::counting_semaphore`（1.7µs）的一万多倍，比 `CV + mutex` 的 `release` P999（8.72ms）还高出一倍多。

两个 P999 不能直接相加，但完整一次“拿 + 还”的 P999 至少不会低于 `release` 自己的 P999，也就是说完整操作的尾延迟至少也在 19ms 以上。同样的情况在 128 线程超订（`acquire` 22.9µs，`release` 4.36ms）和日常高压力 pool（`acquire` 222µs，`release` 261µs；吞吐从 133 万降到 121 万）里都有出现。

对照这套实现（完整代码见文末附录），原因也不复杂：

1. 256 线程超订时，队列里几乎一直有人在等，导致几乎每次 `release()` 都要去抢那把保护等待链表的全局独占 `SRWLOCK`；
2. `acquire()` 的快路径不碰 `SRWLOCK`：`release()` 刚把计数加一，快路径就把 token 拿走了，留下 `release()` 自己卡在 `SRWLOCK` 外面排队、或者在普通模式下持锁遍历链表，甚至在切入饥饿模式分发余下 token 时，持着 `SRWLOCK` 循环调用 `WakeByAddressSingle`；
3. 前面在 `CV + mutex` 上看到的“超订下 `SRWLOCK` 持锁被抢占”，就这样又出现在了混合实现里，只不过主要堵在了 `release()` 这边，**等待并没有消失，只是从 `acquire` 转移到了 `release`。**

另外还有两个实践里不好处理的问题。一个是阈值很敏感：把饥饿阈值从 1ms 降到 100µs，256 线程超订时几乎每个等待者都超过 100µs，一直退不出饥饿模式，吞吐从 243 万掉到 66 万，比 Win32 Semaphore 还慢（Go 的 `sync.Mutex` 选 1ms 大概也是出于同样的考虑）。

另一个是低压力限流器里的退化现象。在 31% 负载的低压力限流器里，混合实现 3 次运行里有 2 次变差（`acquire` P99 从 `std::counting_semaphore` 的 189ns 变成 46.3µs 和 76.3µs，P999 中位数从 `std::counting_semaphore` 的 432.1µs 变成 1.17ms；没触发的那 1 次是 266ns / 232µs）。一开始很容易以为是“误触发饥饿模式导致大量交接”，但把实际触发的次数算一下，数量级对不上：

| 运行（低压力限流器 · 混合实现） | 总操作数 | 饥饿切换次数 | 直接交接次数 | 交接占比 | `acquire` P99 | `acquire` P999 |
| --- | --- | --- | --- | --- | --- | --- |
| 第 1 次 | 236,051 | 32 | 192 | 0.081% | 46.3µs | 1.61ms |
| 第 2 次 | 237,277 | 23 | 109 | 0.046% | 76.3µs | 1.17ms |
| 第 3 次 | 245,012 | 0 | 0 | 0% | 266ns | 232.4µs |

P99 对应大约 2,360 个尾部样本，就算把 192 次直接交接全算进去（还包含预热和收尾阶段），也只够直接解释其中约 8%，而且第 2 次交接更少（109 次）P99 反而更高（76.3µs）。可能是饥饿模式产生了间接影响，也可能是虚拟机调度抖动同时造成了性能退化和饥饿切换。现有数据没法确定因果方向，先如实记下来。

混合实现在纯抢锁（128 线程，没进慢路径）和惊群限流器（256 消费线程，P999 6.26ms、公平性 1.00，不过 50 个 token 逐个唤醒让补桶偏慢，真用在限流器里得补批量 `release`）上确实表现不错。但这次试水至少说明了一件事：想靠自己加一层锁把两种策略合二为一，很容易顾此失彼，目前也确实没有哪一种实现能包打所有场景。

## `std::counting_semaphore` 的上限与包装

最后补一个实战里容易踩的 API 坑。`std::counting_semaphore<LeastMaxValue>` 的上限是编译期模板参数，默认是 `PTRDIFF_MAX`。`std::binary_semaphore` 其实就是 `counting_semaphore<1>`，MSVC 给它单独写了特化，底层用 `atomic<unsigned char>` 配 `exchange`。

在 MSVC 上实测超上限 `release` 的行为：

- `counting_semaphore<50>` 满额后再 `release()`：进程直接被终止（`__fastfail`），Release 版也一样。
- Win32 Semaphore（上限 50）满额后 `ReleaseSemaphore(h, 1)`：返回 `FALSE`（`ERROR_TOO_MANY_POSTS`），计数不变；为空时 `ReleaseSemaphore(h, 60)` 也会整体失败，一个都不放进去。

这里要注意区分标准和实现：在 C++20 标准里，超过上限调 `release()` 属于违反前置条件的未定义行为（UB），而且 `max()` 只保证不小于模板参数 `LeastMaxValue`（其他标准库实现完全可以返回更大的值，也不保证崩溃）。MSVC 在 Release 版里用 `_STL_VERIFY` 强行终止进程，是微软给的防御性安全网，不能当成跨平台可依赖的特性去写业务逻辑。

对于 token 池而言，真正不方便的地方不是上限写死在类型里，而是两条缺口：**没有接口读当前计数，也没有“最多补到上限为止”的操作。** 如果容量要运行时决定，或者限流器需要周期性把桶补满，就得自己包一层记账：

```cpp
class BoundedSemaphore {
public:
    explicit BoundedSemaphore(ptrdiff_t cap) : sem_(cap), avail_(cap), cap_(cap) {}

    void acquire() {
        sem_.acquire();
        avail_.fetch_sub(1, std::memory_order_relaxed);
    }

    // 最多放回 k 个，不超过 cap_；返回实际放回的数量
    ptrdiff_t release_up_to(ptrdiff_t k) {
        ptrdiff_t a = avail_.load(std::memory_order_relaxed);
        for (;;) {
            ptrdiff_t n = (std::min)(k, cap_ - a);  // 括号避开 windows.h 的 min 宏
            if (n <= 0) return 0;
            if (avail_.compare_exchange_weak(a, a + n, std::memory_order_relaxed)) {
                sem_.release(n);
                return n;
            }
        }
    }

private:
    std::counting_semaphore<> sem_;
    std::atomic<ptrdiff_t> avail_;
    const ptrdiff_t cap_;
};
```

这个包装不会超上限的原因在于顺序不变量：`avail_` 在 `acquire` 时晚于真实计数减少，在 `release` 时早于真实计数增加，所以它始终不小于真实可用数，按 `cap_ - avail_` 算出的补发量自然也不会越界。代价也很透明：如果有线程刚 `acquire()` 成功还没来得及减 `avail_`，此时 `release_up_to` 可能少补几个，等下一轮补上就是了。

## 娱乐向打分与选型

下面用一张娱乐向的综合打分图，大概看一下不同实现在各类负载下的倾向，不算严谨评测。

规则是满分 100，每个场景按 `acquire` 的 P50、P99、P999、`release` P999（限流器场景消费线程不还 token，不计这一项）、吞吐和公平性等权平均（饱和限流器不计 `acquire` P50，因为均值固定，P50 只反映谁更不公平）。延迟与吞吐里最好的得 100 分，每比最好值差 10 倍扣 25 分；公平性按与最佳值的比值线性给分：

![娱乐向综合打分总览：满分 100，含 acquire 与 release P999、吞吐与公平性](/images/windows-semaphore-benchmark/score-overview.svg)

日常场景里 `std::counting_semaphore` 均分 97 领先，在高压力 pool（93 对 88）、超订 128 线程（96 对 85）和超订 256 线程（88 对 81）里也都排在混合实现前面。另外混合实现取的是默认版本（饥饿阈值 1ms），数据是后面单独跑的一批，和前三列不是同一轮测的，惊群场景也没把补桶耗时算进去，个位数的分差没必要当真。

回到实际选型，大概就三条：

- 能用 C++20、只在进程内使用、不需要和别的句柄一起等，默认用 `std::counting_semaphore`。从低压力到高压力 pool 再到 128 线程超订，它在 `acquire` 和 `release` 两边的表现都最均衡。
- 项目还在 C++17 及以前，日常负载下直接用 `std::mutex + std::condition_variable`，不用急着换 Win32 Semaphore。
- 两种情况选 Win32 Semaphore：一是 token 长期供不应求，又很在意尾延迟上限和公平性（比如饱和限流器，或者批量唤醒大量消费线程）；二是本来就需要跨进程或者 `WaitForMultipleObjects`。

## 局限与参考资料

最后列一下这组测试的局限：

- 全部数据跑在单台 Azure 虚拟机上，hypervisor 会放大系统调用与跨核唤醒开销，物理机上 Win32 Semaphore 的固定成本通常会更小。
- 持有 token 和两次请求之间的等待都是自旋，模拟的是 CPU 密集型短临界区，没有测持有期间挂起做 IO 的场景。
- 系统调用计数是在调试器断点下测的，调试器会串行化线程、降低竞争，因此计出来的次数只能当成下限。
- Windows 内核、`SRWLOCK` 与 `WaitOnAddress` 的内部细节没有完整官方文档，部分资料来自社区逆向分析，不同 Windows 版本可能有所变动。

参考资料：

- Boost.Thread FAQ：[Why has class semaphore disappeared?](https://www.boost.org/doc/libs/1_31_0/libs/thread/doc/faq.html)
- C++20 同步库提案：[P1135R6 The C++20 Synchronization Library](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2019/p1135r6.html) 与 [P0514R4](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2018/p0514r4.pdf)
- MSVC STL 源码：[stl/inc/semaphore](https://github.com/microsoft/STL/blob/main/stl/inc/semaphore)、[stl/src/atomic_wait.cpp](https://github.com/microsoft/STL/blob/main/stl/src/atomic_wait.cpp)
- Raymond Chen：[A peek behind the curtain of WaitOnAddress](https://devblogs.microsoft.com/oldnewthing/20160826-00/?p=94185)、[Creating a semaphore from WaitOnAddress](https://devblogs.microsoft.com/oldnewthing/20170612-00/?p=96375)
- Microsoft Learn：[Semaphore Objects](https://learn.microsoft.com/en-us/windows/win32/sync/semaphore-objects)、[Slim Reader/Writer (SRW) Locks](https://learn.microsoft.com/en-us/windows/win32/sync/slim-reader-writer--srw--locks)
- 其他生态实现对照：[.NET SemaphoreSlim](https://github.com/dotnet/runtime/blob/main/src/libraries/System.Private.CoreLib/src/System/Threading/SemaphoreSlim.MultiThreading.cs)、[Java Semaphore Javadoc](https://docs.oracle.com/en/java/javase/26/docs/api/java.base/java/util/concurrent/Semaphore.html)、[Go sync.Mutex](https://github.com/golang/go/blob/master/src/internal/sync/mutex.go)、[Go x/sync/semaphore](https://github.com/golang/sync/blob/master/semaphore/semaphore.go)、[Tokio batch_semaphore.rs](https://docs.rs/tokio/latest/src/tokio/sync/batch_semaphore.rs.html)

## 附录

### 混合实现完整对比数据

下表为混合实现同批次 3 次 10 秒运行的中位数（除特别标注外，混合实现均采用默认 1ms 饥饿阈值）：

| 场景 | 实现 | `acquire` P50 | `acquire` P99 | `acquire` P999 | `release` P50 | `release` P999 | 吞吐（ops/s） | 公平性 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 日常高压力 pool · 16 线程 | Win32 Semaphore | 24.7µs | 44.8µs | 69.1µs | 8.8µs | 38.1µs | 40 万 | 1.00 |
| 日常高压力 pool · 16 线程 | `std::counting_semaphore` | 4.7µs | 20.9µs | 88.6µs | 171ns | **2.0µs** | 133 万 | 0.98 |
| 日常高压力 pool · 16 线程 | 混合实现 | 125ns | 32.6µs | 222.2µs | 924ns | **261.1µs** | 121 万 | 0.98 |
| 纯抢锁 · 128 线程 | Win32 Semaphore | 125.4µs | 1.17ms | 6.39ms | 7.5µs | 757.8µs | 71 万 | 0.84 |
| 纯抢锁 · 128 线程 | `std::counting_semaphore` | 660ns | 3.4µs | 7.9µs | 430ns | 3.6µs | 1019 万 | 0.83 |
| 纯抢锁 · 128 线程 | 混合实现 | 716ns | 3.4µs | 9.2µs | 338ns | 2.9µs | 1064 万 | 0.82 |
| 超订 · 128 线程 | Win32 Semaphore | 101.9µs | 205.8µs | 6.32ms | 4.6µs | 610.3µs | 85 万 | 0.93 |
| 超订 · 128 线程 | `std::counting_semaphore` | 106ns | 7.0µs | 58.1µs | 118ns | **1.6µs** | 318 万 | 0.85 |
| 超订 · 128 线程 | 混合实现 | 105ns | 4.4µs | 22.9µs | 126ns | **4.36ms** | 288 万 | 0.86 |
| 超订 · 256 线程 | Win32 Semaphore | 259.1µs | 444.4µs | 6.46ms | 4.8µs | **675.8µs** | 84 万 | 0.91 |
| 超订 · 256 线程 | `std::counting_semaphore` | 100ns | 16.2µs | 22.68ms | 112ns | **1.7µs** | 305 万 | 0.66 |
| 超订 · 256 线程 | 混合实现（饥饿阈值 1ms） | 106ns | 5.9µs | **1.12ms** | 187ns | **19.27ms** | 243 万 | 0.80 |
| 超订 · 256 线程 | 混合实现（饥饿阈值 100µs） | 313.3µs | 1.70ms | 6.78ms | 2.8µs | 1.66ms | 66 万 | 0.89 |
| 惊群 · 256 消费 + 1 补桶 | Win32 Semaphore | 5.01ms | 6.06ms | 6.65ms | —（补桶 P50 131µs） | — | 5.0 万 | 0.98 |
| 惊群 · 256 消费 + 1 补桶 | `std::counting_semaphore` | 22ns | 187.7ms | 658.5ms | —（补桶 P50 346µs） | — | 5.0 万 | 0.44 |
| 惊群 · 256 消费 + 1 补桶 | 混合实现 | 5.01ms | 5.67ms | **6.26ms** | —（补桶 P50 371µs） | — | 5.0 万 | **1.00** |

### 混合实现原型代码

下面是从基准里精简出来的 `HybridBucket` 原型（去掉了统计代码，`ticks()` 读取 TSC），供对照前面分析的 `SRWLOCK` 竞争问题：

```cpp
struct HybridBucket {
    struct Node {
        std::atomic<int> state{0};  // 0 挂起等待，1 已唤醒（去抢），2 已授予（直接交接）
        uint64_t since = 0;
        Node* next = nullptr;
        Node* prev = nullptr;
    };
    std::atomic<int64_t> count;
    std::atomic<int64_t> waiters{0};
    std::atomic<bool> starving{false};
    SRWLOCK lock = SRWLOCK_INIT;  // 只在慢路径和有等待者时使用
    Node* head = nullptr;
    Node* tail = nullptr;
    uint64_t starve_t;

    bool try_take() {
        int64_t c = count.load();
        while (c > 0)
            if (count.compare_exchange_weak(c, c - 1)) return true;
        return false;
    }
    void push(Node* n) { n->prev = tail; n->next = nullptr; (tail ? tail->next : head) = n; tail = n; }
    void unlink(Node* n) {
        (n->prev ? n->prev->next : head) = n->next;
        (n->next ? n->next->prev : tail) = n->prev;
    }
    void grant_locked(Node* h) { unlink(h); waiters.fetch_sub(1); h->state.store(2); }
    void dispatch_locked() {
        while (head && try_take()) {
            Node* h = head;
            grant_locked(h);
            WakeByAddressSingle(&h->state);  // 注意：这里是在持锁状态下发唤醒
        }
    }

    void acquire() {
        if (!starving.load(std::memory_order_relaxed) && try_take()) return;
        Node n;
        n.since = ticks();
        AcquireSRWLockExclusive(&lock);
        if (!starving.load() && try_take()) { ReleaseSRWLockExclusive(&lock); return; }
        push(&n);
        waiters.fetch_add(1);
        if (!starving.load() && try_take()) {
            unlink(&n); waiters.fetch_sub(1);
            ReleaseSRWLockExclusive(&lock);
            return;
        }
        ReleaseSRWLockExclusive(&lock);
        for (;;) {
            int s = n.state.load();
            while (s == 0) { WaitOnAddress(&n.state, &s, sizeof(s), INFINITE); s = n.state.load(); }
            if (s == 2) return;
            AcquireSRWLockExclusive(&lock);
            if (n.state.load() == 2) { ReleaseSRWLockExclusive(&lock); return; }
            if (!starving.load()) {
                if (try_take()) {
                    unlink(&n); waiters.fetch_sub(1);
                    ReleaseSRWLockExclusive(&lock);
                    return;
                }
                if (ticks() - n.since > starve_t) {
                    starving.store(true);
                    dispatch_locked();
                    if (n.state.load() == 2) { ReleaseSRWLockExclusive(&lock); return; }
                }
            }
            n.state.store(0);
            ReleaseSRWLockExclusive(&lock);
        }
    }

    void release() {
        if (!starving.load()) {
            count.fetch_add(1);
            if (waiters.load() == 0) return;
            Node* w = nullptr;
            AcquireSRWLockExclusive(&lock);
            if (starving.load()) dispatch_locked();
            else for (Node* p = head; p; p = p->next)
                if (p->state.load() == 0) { w = p; p->state.store(1); break; }
            ReleaseSRWLockExclusive(&lock);
            if (w) WakeByAddressSingle(&w->state);
            return;
        }
        AcquireSRWLockExclusive(&lock);
        if (!starving.load()) { ReleaseSRWLockExclusive(&lock); release(); return; }
        Node* h = head;
        if (h) {
            bool short_wait = ticks() - h->since < starve_t;
            grant_locked(h);
            if (!head || short_wait) starving.store(false);
        } else {
            starving.store(false);
            count.fetch_add(1);
        }
        ReleaseSRWLockExclusive(&lock);
        if (h) WakeByAddressSingle(&h->state);
    }
};
```

> 顺带提一句这个原型里的生命周期缺陷：`release()` 把 `state` 改成 `2`（或 `1`）、放开 `lock` 之后才调用 `WakeByAddressSingle(&h->state)`。在这个间隙里，等待线程可能已经看到 `state == 2` 直接从 `acquire()` 返回、销毁了栈上的 `Node n`，导致 `WakeByAddressSingle` 拿到的是悬空栈地址。Windows 的 `WaitOnAddress` 只把地址当哈希键、不会解引用崩溃，但在 C++ 语义里属于未定义行为，也可能误唤醒恰好复用同一栈地址的其他等待者。真要上生产，节点生命周期得和唤醒解耦。
