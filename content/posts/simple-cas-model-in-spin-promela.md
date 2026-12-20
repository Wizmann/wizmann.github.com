---
title: "在SPIN/Promela中模拟CAS（Compare-and-Swap）"
date: 2023-12-15T00:00:00+08:00
slug: "simple-cas-model-in-spin-promela"
tags:
  - "SPIN"
  - "Promela"
  - "SPIN/Promela"
  - "CAS"
  - "Compare-and-Swap"
  - "多线程"
aliases:
  - "/simple-cas-model-in-spin-promela.html"
---

Promela没有直接对应CAS（Compare-and-Swap）的指令，不过可以用`atomic`块把比较和修改放在同一个原子操作中。下面的模型有两个worker，分别尝试将共享变量`x`从0改为1，以及从1改为0。

```promela
int x = 0;
bool running = false;

proctype worker0() {
end:
    do
    :: (true) -> {
        atomic {
            if
            :: (x == 0) -> { x = 1; }
            :: else -> skip;
            fi
        }
    }
    od
}

proctype worker1() {
end:
    do
    :: (true) -> {
        atomic {
            if
            :: (x == 1) -> { x = 0; }
            :: else -> skip;
            fi
        }
    }
    od
}

init {
    atomic {
      run worker0()
      run worker1();
    }
    running = true;
}

ltl not_always_0 { [](running -> <>(x == 1)); };
```

LTL属性`not_always_0`要求：`running`成立之后，任何时刻往后都能再次看到`x == 1`。直觉上两个worker会交替修改`x`，但模型的调度也可能一直不运行`worker0`，让`worker1`反复空转。这样的执行路径会使属性失败。

验证时给SPIN的验证器加上`-f`，启用进程级的weak fairness：如果某个进程从某个时刻起持续可执行，它不能被永远忽略。这个模型中的worker循环始终可执行，因此弱公平性排除了其中一个worker永远得不到调度的路径。它是验证时对调度的假设，并不意味着现实中的线程调度必然满足该条件。

生成、编译验证器，并启用acceptance cycle检查和弱公平性：

```bash
spin -a simple-cas.pml
gcc -O2 -o pan pan.c
./pan -m10000 -a -f
```

[参考：Concise Promela Reference > Executing a Promela system](https://spinroot.com/spin/Man/Quick.html)
