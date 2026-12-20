---
title: "使用 SPIN/Promela 对多线程 Concurrent FIFO Queue 进行建模与验证"
date: 2023-12-17T00:00:00+08:00
slug: "SPIN-Promela-Concurrent-Queue-1"
tags:
  - "SPIN"
  - "Promela"
  - "SPIN/Promela"
  - "多线程"
  - "multi-thread"
  - "Queue"
  - "FIFO"
aliases:
  - "/SPIN-Promela-Concurrent-Queue-1.html"
  - "/spin-promela-concurrent-queue-1.html"
---

实现一个多线程队列需要处理不少并发边界（见[《实现一个无锁消息队列》][1]）。这里用SPIN/Promela对其中一种Concurrent FIFO Queue实现建模，检查有限状态空间中的行为。

## 队列设计

队列使用Dummy Head和Dummy Tail节点简化操作，并把Dummy Tail的data字段用作“锁”，避免多个线程同时操作尾节点。实现还利用指针赋值的原子性来减少锁的使用。

## 建模

Promela缺少动态内存操作，模型使用一个简单的静态内存栈管理节点。实际队列长度可以无限增长，为了控制状态空间，这里将最大长度设为3。CAS用循环和`atomic`块模拟，验证时开启weak fairness，避免进程一直得不到调度（见[《在SPIN/Promela中模拟CAS》][2]）。

LTL表达式需要仔细设计。例如队列大小虽然可以取0到3，但某条执行路径可能一直在2和3之间变化。因此声明“永远最终会出现queue size == 1”并不成立。模型还结合代码中的`assert`检查状态，补充LTL属性。

## Promela代码

```promela
#define MAX_CAPACITY 3
#define NUM_NODES MAX_CAPACITY + 2
#define EMPTY -1
#define INVALID_PTR -1

#define QUEUE_NOT_FULL (memptr > 0)
#define QUEUE_NOT_EMPTY (memptr < MAX_CAPACITY)
#define QUEUE_IS_EMPTY (memptr == MAX_CAPACITY)
#define QUEUE_IS_FULL (memptr == 0)

#define HEAD 0

typedef QueueNode {
  int nextptr;
  int data;
};

// 1 dummy head + 1 dummy tail + #(data nodes)
QueueNode nodes[NUM_NODES];

// data nodes + dummy tail
int memory[MAX_CAPACITY + 1];
int memptr = MAX_CAPACITY;
int tail;
int queue_size = 0;

bool running = false;

init {
    int i = 0;
    for (i : 0 ..  NUM_NODES - 1) {
        nodes[i].nextptr = INVALID_PTR;
        nodes[i].data = EMPTY;
    }

    for (i : 0 ..  MAX_CAPACITY - 1) {
        memory[i] = i + 2;
    }
    memory[MAX_CAPACITY] = -1;

    nodes[HEAD].nextptr = HEAD + 1;
    tail = HEAD + 1;

    atomic {
      run worker(0);
      run worker(1);
    }
    running = true;
}

inline update_queue_size() {
    d_step {
        int cur = HEAD;
        int size = 0;
        do
            :: nodes[cur].nextptr != INVALID_PTR -> {
                size++;
                assert(cur != INVALID_PTR);
                cur = nodes[cur].nextptr
            }
            :: else -> break;
        od
        assert(nodes[cur].nextptr == INVALID_PTR);
        size--; // remove HEAD
        assert(size >= 0 && size <= MAX_CAPACITY);
        queue_size = size;
    }
}

inline enqueue(workerId) {
    int cur1 = INVALID_PTR;
    atomic {
        if
        :: (memptr - 1 >= 0) -> {
            cur1 = memory[memptr - 1];
            memory[memptr - 1] = -1;
            memptr--;
            assert(nodes[cur1].data == EMPTY);
            assert(nodes[cur1].nextptr == INVALID_PTR);
        }
        :: else -> skip
        fi
    }

    if
    :: cur1 != INVALID_PTR -> {
        do
        :: (true) -> {
            // CAS
            atomic {
                if
                :: (nodes[tail].data == EMPTY) -> {
                    nodes[tail].data = workerId;
                    break
                }
                :: else -> skip;
                fi
            }
            update_queue_size();
        }
        od

        nodes[tail].nextptr = cur1;
        tail = cur1;
    }
    :: else -> skip
    fi
}

inline dequeue(workerId) {
    int cur2 = INVALID_PTR;
    do
    :: (true) -> {
        int nxt2 = nodes[HEAD].nextptr;
        cur2 = INVALID_PTR;
        if
        :: (nxt2 != tail) -> {
            cur2 = nxt2;
            atomic {
                update_queue_size();
                if
                :: (nodes[HEAD].nextptr == nxt2 && nxt2 != tail) -> {
                    nodes[HEAD].nextptr = nodes[cur2].nextptr;
                    nodes[cur2].nextptr = INVALID_PTR;
                    nodes[cur2].data = EMPTY;
                    update_queue_size();
                    break
                }
                :: else -> skip;
                fi
            }
        }
        :: else -> break
        fi
    }
    od

    if
    :: (cur2 != INVALID_PTR) -> {
        d_step {
            assert(nodes[cur2].nextptr == INVALID_PTR);
            assert(nodes[cur2].data == EMPTY);
            assert(memptr + 1 <= MAX_CAPACITY);

            int i;
            for (i : 0 ..  memptr - 1) {
                assert(memory[i] != cur2);
            }
            assert(memory[memptr] == -1);

            memory[memptr] = cur2;
            memptr++;
        }
    }
    :: else -> skip
    fi
}

proctype worker(int workerId) {
end:
    do
    :: (QUEUE_NOT_FULL) -> enqueue(workerId);
    :: (QUEUE_NOT_EMPTY) -> dequeue(workerId);
    od
}

ltl valid_first_node { []( running -> ((nodes[HEAD].nextptr != INVALID_PTR) && (nodes[HEAD].nextptr < NUM_NODES)) ); }
ltl not_always_empty { [](running -> (QUEUE_IS_EMPTY -> <>QUEUE_NOT_EMPTY)); };
ltl not_always_full { [](running -> (QUEUE_IS_FULL -> <>QUEUE_NOT_FULL)); };
ltl size_change_by_1 { [](running -> (
                            (queue_size == 0 U queue_size == 1) ||
                            (queue_size == 1 U (queue_size == 0 || queue_size == 2)) ||
                            (queue_size == 2 U (queue_size == 1 || queue_size == 3)) ||
                            (queue_size == 3 U queue_size == 2))) }
```

## 讨论

Promela与C/C++混合编程能否解决模型中的一些困难，以及要付出什么代价，还可以继续研究。代码中的LTL属性也需要进一步检查：它们覆盖了哪些行为，还有哪些正确性要求没有表达出来？

[《实现一个无锁消息队列》][1]中还有其他多线程队列实现，后续可以继续验证。

[1]: /implement-non-blocking-queue.html
[2]: /simple-cas-model-in-spin-promela.html
