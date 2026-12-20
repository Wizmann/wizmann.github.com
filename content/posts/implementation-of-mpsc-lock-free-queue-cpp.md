---
title: "一个“一读多写”无锁队列的实现"
date: 2026-01-17T20:00:00+08:00
slug: "implementation-of-mpsc-lock-free-queue-cpp"
tags:
  - "C++"
  - "Concurrency"
  - "Lock-Free"
  - "MPSC"
  - "Atomic"
  - "Memory Model"
summary: "用 C++11 atomic 实现一个定长 MPSC 队列，讨论入队、出队和内存序。"
aliases:
  - "/implementation-of-mpsc-lock-free-queue-cpp.html"
---

多个工作线程需要向同一个 Socket 写数据时，可以让它们先把数据放进队列，再由一个线程负责写入。这里实现一个多生产者、单消费者（MPSC）的定长 Ring Buffer，使用 C++11 的 `std::atomic` 协调线程。

队列使用固定数组，不需要在入队时动态分配内存。长度取 2 的幂，这样可以用位与（`&`）代替取模（`%`）。下面也会讨论各个原子操作选用的内存序，以及生产者和消费者之间的数据发布。

## 生产者入队

多个生产者需要先竞争一个空 Slot，再把数据放进去：

```cpp
bool try_enqueue(T* item) noexcept
{
    if (item == nullptr) return false;

    // 1. 获取当前尾部索引的快照（无需同步）
    size_t cur_tail = m_tail.load(std::memory_order_relaxed);

    for (;;)
    {
        const size_t next_tail = (cur_tail + 1) & m_mask;
        
        // 2. 获取头部索引（需要同步，以感知消费者的进度）
        const size_t head = m_head.load(std::memory_order_acquire);

        // 队列满
        if (next_tail == head) return false;

        // 3. 尝试抢占 Slot (CAS)
        if (m_tail.compare_exchange_weak(
                cur_tail,
                next_tail,
                std::memory_order_acq_rel, // 成功：建立同步点
                std::memory_order_relaxed)) // 失败：仅重试
        {
            // 4. 抢占成功，物理写入数据并发布
            m_slots[cur_tail].store(item, std::memory_order_release);
            return true;
        }

        // CAS 失败：cur_tail 已被自动更新为最新值，进入下一次循环重试
    }
}

```

### 读取索引

```cpp
size_t cur_tail = m_tail.load(std::memory_order_relaxed);
// ...
const size_t head = m_head.load(std::memory_order_acquire);

```

`tail` 使用 `relaxed` 读取，得到的是用于 CAS 的候选值；如果有其他生产者先推进了 `tail`，CAS 会失败并更新 `cur_tail`，然后重试。读取 `head` 时使用 `acquire`，与消费者释放 Slot 时推进 `head` 的 `release` 配合，让生产者看到消费者的进度和之前清理 Slot 的操作。

### 竞争 Slot

```cpp
if (m_tail.compare_exchange_weak(cur_tail, next_tail, 
                                 std::memory_order_acq_rel, 
                                 std::memory_order_relaxed))

```

成功推进 `tail` 的线程获得当前位置的写入权。这里使用 `compare_exchange_weak`：

```cpp
m_tail.compare_exchange_weak(cur_tail, next_tail, ...)
```

`weak` 允许伪失败，即值没有改变时也可能返回失败。在 ARM、PowerPC 等架构上，这可以让调用方直接在外层循环重试。`strong` 则会处理伪失败，直到成功或者发现值确实改变；在某些架构上这可能需要内部重试。

这里重新计算 `next_tail` 的成本很低，所以使用 `weak` 并放在循环里重试。如果 CAS 之前的计算十分昂贵，使用 `strong` 可以避免伪失败时重新执行这些计算。具体性能仍要看编译器和目标架构。

CAS 成功时使用 `acq_rel`。这里的 `acquire` 用来约束后面的 Slot 写入，`release` 用来发布此前的操作并通知消费者 `tail` 已经推进。失败时只需要重试，因此使用 `relaxed`。相比默认的 `seq_cst`，这段代码试图只在需要的位置建立同步关系；`seq_cst` 还要提供更强的顺序保证，在某些平台上可能需要额外指令。

### 发布数据

```cpp
m_slots[cur_tail].store(item, std::memory_order_release);

```

推进 `tail` 后，生产者才将指针写入 Slot。这里的 `release` 与消费者读取同一 Slot 的 `acquire` 配合：消费者读到该指针时，也能看到生产者在发布之前对 `item` 所做的初始化。

## 消费者出队

```cpp
T* try_dequeue() noexcept
{
    // 1. 本地状态读取（relaxed）
    const size_t head = m_head.load(std::memory_order_relaxed);
    // 2. 获取尾部索引（acquire，感知生产者的发布）
    const size_t tail = m_tail.load(std::memory_order_acquire);

    if (head == tail) return nullptr;

    T* item = nullptr;
    
    // 3. 关键：自旋等待数据发布完成
    while ((item = m_slots[head].load(std::memory_order_acquire)) == nullptr)
    {
        std::this_thread::yield();
    }

    // 4. 消费完成，回收 Slot
    m_slots[head].store(nullptr, std::memory_order_relaxed);
    
    // 5. 推进 Head，向生产者宣告资源释放
    m_head.store((head + 1) & m_mask, std::memory_order_release);

    return item;
}

```

消费者先读取 `head` 和 `tail`，如果相等，就返回空。注意生产者是先推进 `tail`，再写入 Slot，因此 `head != tail` 时，对应的 Slot 仍可能是空指针。消费者需要循环读取该 Slot，直到生产者完成发布；等待期间用 `yield()` 让出 CPU。

需要注意一点：如果某个生产者刚通过 CAS 抢到 `tail` 就被操作系统挂起，消费者在自旋等待这个 Slot 发布时会跟着卡住。因此严格按学术定义来看，这个实现更接近“无互斥锁（lockless）”，而不是严格的 lock-free。

## 两条同步关系

数据发布依靠 `m_slots[i]`：生产者以 `release` 写入指针，消费者以 `acquire` 读到它后，就能看到发布前的对象初始化。

Slot 的复用依靠 `m_head`：消费者清空 Slot 后，以 `release` 推进 `head`；生产者通过 `acquire` 观察到 `head` 的推进后，就能看到此前的清理操作。

代码中还有几处 `relaxed` 操作：CAS 失败后的重试、消费者清空 Slot，以及消费者读取自己的 `head`。这些操作本身不负责跨线程通知，对应的同步由上面两条 release-acquire 链完成。

完整实现见 [Full Code](https://gist.github.com/Wizmann/57e6ec4fb326f7acb8a46fe8a4b658fc)。
