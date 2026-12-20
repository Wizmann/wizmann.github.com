---
title: "快路径、自旋与广播：Windows 上 Event 与条件变量的实测"
date: 2026-12-20T19:00:00+08:00
slug: "windows-event-vs-cv"
tags:
  - C++
  - Windows
  - Concurrency
  - Performance
draft: false
math: false
summary: "在 Windows 上实测内核 Event、std::condition_variable 与 WaitOnAddress 在快路径、乒乓交接、队列和广播场景下的表现，并附同机 WSL2 Linux 的 futex/eventfd 对照。"
---

[上一篇测了 Windows 上三种 Semaphore 实现](/posts/windows-semaphore-benchmark/)，这篇接着测另一组常用的等待原语：Windows 内核 Event、`std::condition_variable` 加 mutex，以及更底层的 `WaitOnAddress`。

它们都能做“一个线程等、另一个线程通知”，但换个场景胜负就会完全反过来：双线程立即往返（乒乓）时，条件变量比 Event 快 **41 倍**；换成 64 线程同时广播，手动重置 Event 全员放行又比条件变量快近 **3 倍**。

![同一台机器上的反转：双线程立即乒乓 vs 64 线程广播](/images/windows-event-vs-cv/opening-reversal.svg)

## 结论先说

**大多数条件等待直接用 `std::condition_variable`。** 只有两种情况值得换 Windows Event：一是工作线程大概率长期空闲、每次几乎必然真阻塞，二是需要一次广播放行几十个以上线程且关心全员就绪时间。

| 场景 | 实测表现 | 需要注意的取舍 |
| --- | --- | --- |
| 信号已到达（无阻塞快路径） | `WaitOnAddress`（19.2 ns）和条件变量（40.6 ns）远快于 Event（343.1 ns） | 前提是条件已满足；一旦跨核阻塞唤醒，差距会大幅缩小 |
| 双线程高频短交接（立即乒乓） | 条件变量来回 P50 676 ns，比 Event（27.8 µs）快约 41 倍 | 按单次交接均摊，条件变量反而省近 10 倍 CPU；但回信方只要延迟 10 µs，条件变量退回内核阻塞，优势基本消失 |
| 单等待线程已挂起后再唤醒 | Event（13.6 µs）与不自旋的 `alert` 对照（13.4 µs）P50 几乎一致 | 128 线程超订下尾延迟会拉开：`alert` 对照的 P999（8.16 ms）比 Event（6.13 ms）高约 33% |
| 生产消费队列（2 生产 + 4 消费） | 条件变量 P50 更好（1.53 µs 对 3.09 µs），Event 的 P99 更低（17.5 µs 对 20.1 µs） | 自动重置 Event 多次通知会合并，消费端必须循环排空队列，取任务仍要抢外层 mutex |
| 一次广播释放多个等待线程 | 手动重置 Event 全员返回更快（4/8/64 线程分别快 1.56 / 1.98 / 2.92 倍） | 64 线程下第一个返回反而是条件变量更快（14.5 µs 对 46.3 µs）；Event 循环复用还需处理 `ResetEvent` 竞态 |

## 测试对象与环境

测试机器与上一篇相同（Azure 虚拟机 `Standard_D16s_v6`，Xeon Platinum 8573C，8 物理核 / 16 逻辑核，Windows 11，MSVC `/O2 /std:c++20 /MT`），每个配置跑 3 次取中位数。本文只拿 Event 对标类似条件变量的单对象等待（`WaitForSingleObject`），不涉及跨进程和多句柄等待。

参加对比的四类实现，在语义上本来就有分工：

- Event：内核对象，自带二值状态。一对一交接和队列用自动重置版（连续多次 `SetEvent` 会合并），广播用手动重置版（需显式 `ResetEvent` 复位）。
- 条件变量：`std::mutex` + `std::condition_variable`，本身不存信号，只把谓词检查和释放锁挂起衔接起来（MSVC 底层走 `CONDITION_VARIABLE` + `SRWLOCK`）。
- `WaitOnAddress`：更底层的用户态等待积木，监测内存地址值是否变化；状态机、内存序和重试循环均由实验代码手写组合。
- 显式自旋版：在调用 `WaitOnAddress` 挂起之前，先在用户态自旋最多 20 µs。

另外在“纯内核阻塞唤醒”一节里加了一个 `alert` 对照组：不自旋，直接调 Windows 未文档化的 `NtWaitForAlertByThreadId`，专门用来把用户态快路径和自旋剥离掉做底噪对照（不是生产方案）。

## 快路径与短交接：41 倍差距怎么来的

**条件变量的 41 倍优势全靠避开了内核挂起。** 一旦对端回应变慢、超出用户态短等待能接住的窗口（比如延迟 10 µs），条件变量照样得进内核，优势立刻消失。

![单线程快路径与双线程乒乓来回耗时对比](/images/windows-event-vs-cv/pingpong-and-fastpath.svg)

图 2 左边是无阻塞的单线程快路径。Event 每次都要进内核（一 `Set` 一 `Wait` 两次系统调用，和上一篇单次 `WaitForSingleObject` 约 195 ns 对得上），而条件变量和 `WaitOnAddress` 发现条件已经满足，纯用户态就返回了。同理，热循环里检查退出标志时，读一个 `atomic` 只要 0.3 ns，拿零超时 `WaitForSingleObject(h, 0)` 轮询 Event 要 186 ns，高频轮询绝对不要碰内核对象。

图 2 右上和图 3 是双线程立即乒乓。高频交接下条件变量不仅快 41 倍，按单次交接均摊的 CPU 消耗反而比 Event 省了近 10 倍——因为 Event 每次来回都要两次进内核挂起和调度唤醒。只有换到低频等待、对端经常卡很久的场景，用户态自旋空烧的 CPU 才会反超。

![双线程立即乒乓：吞吐与单次交接 CPU 开销](/images/windows-event-vs-cv/pingpong-cpu-efficiency.svg)

图 2 右下揭开了答案：回信方一旦延迟 10 µs，Event 刚好慢了 10 µs（说明它本来每次就都进内核），而条件变量直接从 676 ns 掉到 34.0 µs，退回到和 Event 同一个量级。显式自旋 20 µs 的版本能把 10 µs 接在用户态里（P50 10.3 µs），不过没接住的尾部照样把 P99 拉到了 17.5 µs。

## 真的阻塞进内核之后，差距还大吗

**剥掉用户态快路径和自旋后，单对线程真挂起时两条内核路径几乎没有差别；但 CPU 超订后，尾延迟会拉开 33%。**

![纯内核阻塞唤醒对比：单对线程 P50 与 64 对超订 P999](/images/windows-event-vs-cv/blocked-wakeup.svg)

虽然都会把线程挂进内核，但两条路径不同：Event 走传统内核对象，要查句柄表、改内核对象状态并进出等待链表；条件变量和 `WaitOnAddress` 底层走 Windows 8 引入的 `NtWaitForAlertByThreadId`，没有内核同步对象，只在用户态管状态，进内核纯粹按线程 ID 挂起或唤醒。

图 4 左边（通知前先等 200 µs 确保对方已阻塞）说明，在核空闲时，对象查表那几百纳秒跟跨核调度唤醒的十几微秒比起来几乎看不出来（约 13.5 µs，和上一篇 Semaphore 的 ~14.3 µs 吻合）。但到了图 4 右边，128 线程挤在 16 核上超订 8 倍后，调度排队成了主角，`alert` 这种在用户态登记等待者再进内核的写法更容易在间隙被时间片切走，P999 也就比 Event 高了 33%。

## 生产消费队列：P50 与 P99 反转

放到生产消费队列里，条件变量和 Event 不再是一边倒：**中负载下条件变量的 P50 快一倍，但 Event 的 P99 更稳**；另外在突发批量队列里，只看三次中位数会直接抹平单轮毫秒级毛刺。

![生产消费队列：P50 与 P99 反转，以及被中位数隐藏的单轮毛刺](/images/windows-event-vs-cv/queue-latency.svg)

左图是共用外层 mutex 的中负载队列（2 生产 + 4 消费，固定 24 万任务/秒，消费端 CPU 利用率约 60%）。两者吞吐相同，差别落在入队到取出的延迟分布上：看重常态响应选条件变量，看重尾部平稳选 Event。用自动重置 Event 做队列要注意，多次 `SetEvent` 会合并，消费端必须循环排空队列，取任务也照样要抢外层 mutex。

右图是突发批量队列（1 生产每 100 µs 推 8 个任务，8 消费处理）。`WaitOnAddress` 第一轮出现了 1.19 ms 的尖刺（中位数的 25.6 倍），但按三次中位数统计却和 Event 完全打平。做尾延迟评测不能只看跨运行中位数。

## 广播：谁先醒，谁最后醒

**广播大量线程时，手动重置 Event 全员放行快近 3 倍，但第一个线程起步反而是条件变量更快。**

![广播场景：手动重置 Event 与 CV notify_all 的扩展性与 64 线程拆解](/images/windows-event-vs-cv/broadcast-scaling.svg)

背后的原因和上一篇批量释放 Semaphore 一样。系统调用探针显示，手动重置 Event 只进 1 次内核由内核批量把等待链表标成就绪，而 `notify_all` 是通知方逐个发唤醒（64 线程通知方返回 448.5 µs，和上一篇 64 线程惊群里 `CV notify_all` 的补桶耗时一微秒都不差）。

这也解释了图 6 右边的反转：`notify_all` 逐个唤醒时，第 1 个线程立刻就被放出去跑了（14.5 µs），剩下 63 个慢慢排完；手动重置 Event 是一次进内核成批处理，头一个起步稍晚（46.3 µs），但全员收尾快得多。另外手动重置 Event 通知方自己也花了 158.7 µs，如果业务需要循环复用同一道屏障，还要把 `ResetEvent` 和同步协议的成本算进去。

## 成熟项目与 Linux 对照

如果觉得内核 Event 已经过时，翻一下主流项目的 Windows 源码就会打消这个念头：

- MSVC STL 的 `std::condition_variable` 底层用 Windows `CONDITION_VARIABLE` + `SRWLOCK`；
- Go runtime 在 Windows 上的线程休眠/唤醒给每个工作线程 M 配的是一个 Win32 内核 Event；
- Chromium 线程池在 Windows 上停放空闲工作线程用的 `WaitableEvent`，底层也是自动重置内核 Event。

原因很实在：调度器前面本来就有自己的用户态任务队列和短自旋，真走到“把工作线程停进 OS”这一步时，往往意味着活干完了要长时间空闲。此时 Event 阻塞后的唤醒延迟跟用户态原语差不多，也不会多烧自旋 CPU。

最后顺手在同机 **WSL2 Linux** 上跑了一组双线程立即乒乓对照（嵌套虚拟化环境，绝对数字不和 Windows 横比，只看内部规律）：

![WSL2 Linux 对照：双线程立即乒乓来回 P50 与 P99](/images/windows-event-vs-cv/wsl2-linux-pingpong.svg)

图 7 验证了和 Windows 一模一样的规律：不自旋的 `futex`、`pthread_cond` 和 `eventfd` 阻塞后 P50 全部重合在 109.1 µs；`libstdc++` 的 `std::atomic::wait` 靠内置短自旋把 P50 压到 418 ns，但没赶上窗口的 P99 立刻回到 130.6 µs；显式自旋 20 µs 虽能把立即乒乓的 P50 和 P99 都压到几百纳秒，但加上 10 µs 回信延迟后，P99 照样会回到 105.0 µs（注：`eventfd` 默认是计数器，这里只作纯内核通知对象参照）。

## 小结与选型

- 常规共享状态加条件等待，默认用 `std::condition_variable` + `std::mutex`，语义清楚且自带快路径。
- 工作线程大概率长期空闲、偶尔唤醒，用 Windows Event 很合适，阻塞唤醒成本与用户态原语在同一起跑线。
- 一次批量放行几十个以上线程，关心全员完成选手动重置 Event，关心第一个最快起步选条件变量。
- 高频短交接追求亚微秒延迟，可用用户态快路径配可控自旋，但必须同时盯住超订表现和 P99/P999。
- 需要跨进程或 `WaitForMultipleObjects`，直接用 Event 等内核句柄对象。

参考资料：

- [Windows WaitOnAddress 文档](https://learn.microsoft.com/en-us/windows/win32/api/synchapi/nf-synchapi-waitonaddress)
- [Windows Event Objects 文档](https://learn.microsoft.com/en-us/windows/win32/sync/event-objects)
- [MSVC STL 同步原语实现：`primitives.hpp`](https://github.com/microsoft/STL/blob/7581ffdf333eb8d85f5daf254687a0cc332f9336/stl/src/primitives.hpp)
- [Go runtime Windows 线程休眠/唤醒：`os_windows.go`](https://github.com/golang/go/blob/203c30e5a71d9c7be4c271af79364a1120c6c541/src/runtime/os_windows.go)
- [Chromium `WorkerThread`](https://chromium.googlesource.com/chromium/src/+/87df5a4a92e1cbb94c67996567aee6785daca28a/base/task/thread_pool/worker_thread.h) 与 [Windows `WaitableEvent`](https://chromium.googlesource.com/chromium/src/+/87df5a4a92e1cbb94c67996567aee6785daca28a/base/synchronization/waitable_event_win.cc)
- 姊妹篇：[插队还是排队：Windows 上三种 Semaphore 实现的取舍](/posts/windows-semaphore-benchmark/)
