---
title: "从一道最小值问题说起：三分法与整数三分"
date: 2026-12-26T15:54:00+08:00
slug: "integer-ternary-search"
tags:
  - Algorithm
  - Competitive Programming
draft: false
math: true
summary: "从一道假想的 GPU 与 API 计费题出发，把净节省额推成凹函数（对应总成本为凸函数），再讨论连续三分、整数三分和平台陷阱。"
---

最近碰到一道假想题：假设上线了一个服务，既可以租专用 GPU 处理请求，也可以把超出的流量交给按量计费的 API。问整个周期固定租多少张 GPU，总花费最小。借用 GPU 和 API 只是为了设定场景，后面重点聊怎么把这类问题推成凹函数，以及连续三分和整数三分的门道。

## 题目与公式

整个周期共 $H \ge 1$ 小时，第 $t$ 小时有 $d_t \ge 0$ 个请求；$R, a, b$ 为正整数。周期内固定租用 $k \ge 0$ 张 GPU，每张卡每小时租金 $a$（忙闲都要付）、最多处理 $R$ 个请求，超出 $kR$ 的部分交给 API，每单位收费 $b$；如果多个 $k$ 费用并列最低，返回最小的 $k$。

拿一组 4 小时的样例看图（请求量为 10、10、30、50，$R=10, k=2$）：

![四小时请求分别为 10、10、30、50；GPU 每小时处理上限为 20，其余请求交给 API](/images/integer-ternary-search/demand.svg)

每小时的总请求 $d_t$ 被水平线 $kR$ 切成两截，把固定租金和橙色溢出部分加起来，总费用为：

$$
C(k)=\underbrace{Hka}_{\text{GPU 租金}}
 +\underbrace{b\sum_{t=1}^{H}\max(0,d_t-kR)}_{\text{API 费用}}.
$$

按 $a=5, b=1$ 算，图里租金 40 加上 API 溢出 40，$C(2)=80$。

## 函数的形状

直接盯着 $C(k)$ 找最小值也行，但反过来算“比全用 API 省了多少钱”，函数形状会直观得多。

一张卡都不租时，全走 API 的花费是常数 $C(0) = b\sum_{t=1}^{H} d_t$。记净省钱为 $G(k) = C(0) - C(k)$，展开相减：

$$
\begin{aligned}
G(k) &= b\sum_{t=1}^{H} d_t - \left(Hka + b\sum_{t=1}^{H}\max(0, d_t - kR)\right) \\
&= b\sum_{t=1}^{H}\underbrace{\bigl(d_t - \max(0, d_t - kR)\bigr)}_{\min(d_t, kR)} - Hka \\
&= \underbrace{b\sum_{t=1}^{H}\min(d_t, kR)}_{\text{少付的 API 费}} - \underbrace{Hka}_{\text{多掏的 GPU 租金}}.
\end{aligned}
$$

括号里的化简看上面柱状图一眼就能明白：整根柱高 $d_t$ 减去橙色溢出，剩下的正是下面蓝色 GPU 接走的 $\min(d_t, kR)$。因为 $C(0)$ 固定，求 $C(k)$ 最小等价于求 $G(k)$ 最大，图像上相当于把 $C(k)$ 关于水平线 $y=C(0)/2$ 上下翻过来。

为什么 $G(k)$ 是凹函数？先看单独一个小时（以 $d_t=30, R=10$ 为例）：

![某小时有 30 单位请求，每个 GPU 最多处理 10 单位；处理量达到 30 后不再增加](/images/integer-ternary-search/single-hour.svg)

需求吃饱前，每加 1 张卡多接 $R$ 个请求；达到 $d_t$ 后就躺平，斜率从 $R$ 掉到 $0$，绝不会平了之后又往上翘。

再把全部 $H$ 个小时叠起来，对比固定租金直线 $Hka$：

![四小时叠加后，省下的 API 费越爬越平，而 GPU 总租金是一条斜率固定的直线](/images/integer-ternary-search/api-vs-rent.svg)

随着 $k$ 增加，吃饱躺平的小时只增不减，所以省下的 API 费（蓝线）越爬越平；而总租金（橙线）每步固定涨 $Ha$。蓝线与橙线的高度差就是净省钱 $G(k)$（图里用绿竖线标出），单独画出来：

![四小时样例中，节省的费用随 GPU 数量先升后降，相邻变化依次为 20、0、0、负 10、负 10](/images/integer-ternary-search/saving-curve.svg)

每加一张卡，净收益变化一步步变小（典型情况先升后降，极值也可能落在左边界 $k=0$ 或右边界 $k=K$）。斜率单调不增、开口向下的曲线就是凹函数，对应的原成本 $C(k)$ 则是开口向上的凸函数。按并列取最小规则，样例取 $k=1$。

## 连续函数的三分

凹函数找最高点可以上三分：在 $[left, right]$ 取三等分点 $m_1 \lt m_2$，比较函数值就能排掉一侧。

![连续单峰函数三分：左点较低则丢弃左侧，右点较低则丢弃右侧](/images/integer-ternary-search/continuous-max.svg)

因为曲线开口向下，$f(m_1) \lt f(m_2)$ 时最高点不可能在 $m_1$ 左侧；$f(m_1) \gt f(m_2)$ 时不可能在 $m_2$ 右侧；相等时保留左侧即可。

```python
def ternary_real(f, left, right):
    # 返回连续区间 [left, right] 上最大值位置的近似值
    for _ in range(100):
        third = (right - left) / 3.0
        m1 = left + third
        m2 = right - third
        if f(m1) >= f(m2):
            right = m2
        else:
            left = m1
    return left + (right - left) / 2.0
```

在精确算术下，100 次迭代会把区间缩到 $(2/3)^{100} \approx 2.4 \times 10^{-18}$。用固定次数比写 `while right - left > 1e-9` 更省心，能避免浮点精度耗尽时死循环（前提是 `right - left` 在浮点范围内有限，且函数值差异未被舍入抹平）。求最大值的估计再算一下 `f(ternary_real(...))` 即可。

## 整数三分的限制与平台问题

把三分搬到整数 $k$ 上会多出两个问题。

一是小区间取点重合。整数除法向下取整，区间只剩两三个数时三等分点会贴到端点上。最省心的处理是 `right - left > 3` 时才继续三分，最后剩 1 到 4 个整数直接枚举，顺带解决并列取最小下标。

二是平台陷阱。很多人把三分条件记成“先不减、后不增（单峰）”，但整数上（甚至连续弱单峰函数上）遇到中途平台就会出错：

![最高处有平台可以向左收缩；上升途中有平台时，相等也可能意味着最高点在右侧](/images/integer-ternary-search/integer-platforms.svg)

只有峰顶有平台（左图）时，遇到相等往左缩能保住最左最高点 `5`；但如果平台长在半山腰（右图），对 `[0, 6]` 采样 `m1=2, m2=4` 同时踩到 `1`，往左缩就会把右边真正的最高点 `3` 切掉。所以仅靠“先不减、后不增”并不足以保证整数三分安全。

## 这道题为什么可以整数三分

右图反例之所以出错，是因为差值停成 `0` 之后又重新涨回 `+1`。本题的 $G(k)$ 不会这样，把相邻差值 $\Delta(k) = G(k+1) - G(k)$ 写出来：

$$
\Delta(k) = G(k+1) - G(k) = b\sum_{t=1}^{H}\bigl(\min(d_t, (k+1)R) - \min(d_t, kR)\bigr) - Ha.
$$

括号里就是单小时折线的台阶差：新增第 $k+1$ 张卡能多接的请求只会随 $k$ 变大而减少（直至为 $0$）。所以 $\Delta(k)$ 单调不增，这就是离散凹性。

看两个缩区间分支为什么一定安全：

![离散凹函数的两种三分情况：左点不低于右点时删除右侧，左点较低时删除左侧](/images/integer-ternary-search/concave-proof.svg)

区间总变化等于沿途差值之和 $G(m_2) - G(m_1) = \sum_{i=m_1}^{m_2-1}\Delta(i)$：

- 若 $G(m_1) \ge G(m_2)$，总变化 $\le 0$。既然差值单调不增，最后一步必有 $\Delta(m_2 - 1) \le 0$（否则前面每步都 $\gt 0$，总和不可能 $\le 0$），因此 $m_2$ 右边不会再升到比 $G(m_2)$ 更高；又因为左边的 $m_1$ 不比 $m_2$ 差，按并列取最小下标，$m_2$ 自己也能删掉，留下 $[left, m_2-1]$（左图中间夹着更高的 6 仍会保留）。
- 若 $G(m_1) \lt G(m_2)$，总变化 $\gt 0$。同样因为差值不增，第一步必有 $\Delta(m_1) \gt 0$（否则后面每步都 $\le 0$，走不出正收益），于是 $m_1$ 左边全在严格爬坡，删掉 $[left, m_1]$ 不会丢答案。

```python
def ternary_int(f, left, right):
    # 闭区间 [left, right]；返回最大值对应的最小下标
    while right - left > 3:
        third = (right - left) // 3
        m1 = left + third
        m2 = right - third
        if f(m1) >= f(m2):
            right = m2 - 1
        else:
            left = m1 + 1

    return max(range(left, right + 1), key=lambda x: (f(x), -x))
```

> 既然 $\Delta(k)$ 单调不增，这题其实也能直接二分找最后一个满足 $\Delta(i) \gt 0$ 的位置，答案就是 $i+1$（全都不大于 0 则取 `0`）。不过在同类题里，有时不想手推差分式子或折腾差分边界，确认凹性后直接上整数三分会更省心。

## 回到题目与实现

搜索上界取 $K = \lceil \max(d_t) / R \rceil$ 即可，此时最忙一小时也能被 GPU 全接住，再加卡纯交租金（全 0 流量时上界为 0）。

若每次 `cost(k)` 都遍历 $H$ 小时，多组查询会超时。先把 $d_t$ 排序并做前缀和，用 `bisect_right` 找到第一个大于 $kR$ 的位置 $i$，后面 $(H-i)$ 小时全会溢出，就能在 $O(\log(H+1))$ 内算出费用：

```python
from bisect import bisect_right


def prepare(values):
    d = sorted(values)
    prefix = [0]
    for value in d:
        prefix.append(prefix[-1] + value)
    return d, prefix


def solve_query(d, prefix, step, a, b):
    hours = len(d)  # 题目保证至少有一小时
    all_api_cost = b * prefix[-1]

    def cost(k):
        limit = k * step
        i = bisect_right(d, limit)
        excess = prefix[-1] - prefix[i] - (hours - i) * limit
        return hours * k * a + b * excess

    def saving(k):
        return all_api_cost - cost(k)

    right = (d[-1] + step - 1) // step
    k = ternary_int(saving, 0, right)
    return k, cost(k)


d, prefix = prepare([10, 10, 30, 50])
print(solve_query(d, prefix, 10, 5, 1))  # (1, 80)
```

预处理耗时 $O(H\log(H+1))$，每组查询耗时 $O(\log(K+2)\log(H+1))$，空间为 $O(H)$。

参考：[cp-algorithms: Ternary Search](https://cp-algorithms.com/num_methods/ternary_search.html)。
