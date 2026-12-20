---
title: "DRAM 没有风水，SRAM 有一点：从超算内存故障看系统分析方法论"
date: 2026-07-02T00:00:00+08:00
slug: "feng-shui-of-supercomputer-memory"
tags:
  - "论文阅读"
  - "可靠性"
  - "超算"
  - "DRAM"
  - "SRAM"
  - "数据中心"
  - "方法论"
aliases:
  - "/feng-shui-of-supercomputer-memory.html"
---

论文《Feng Shui of Supercomputer Memory: Positional Effects in DRAM and SRAM Faults》研究了一个挺有意思的问题：大型超算里的内存故障，和芯片供应商、使用时间、机房位置以及海拔分别有什么关系？

作者分析了两个美国 DOE 体系内的超算系统。Cielo 位于 Los Alamos，高海拔，约有 8,500 个节点，使用 DDR3；观测时间为 15 个月，约 230 亿 DRAM device-hours。Jaguar 位于 Oak Ridge，海拔较低，有 18,688 个节点，使用 DDR2；观测时间为 11 个月，约 171 亿 DRAM device-hours。

这两组生产环境的数据很大，但分析时仍然要注意怎么定义故障、怎么选分母，以及怎么处理不同供应商和设备在机房里的分布。后面有一个 rack 位置效应的例子，挺能说明问题。

## fault 和 error

论文先区分了两个词：fault 是故障原因，error 是故障造成的错误状态。比如一个 DRAM bit 出了问题，程序每次访问它，ECC 都可能记录一条 corrected error。日志里有几百条 error message，底层可能只有一个 fault。

因此，error count 同时受到 fault rate、workload 的访问模式和日志行为影响。某个地址报错多，也可能只是因为它被访问得多。作者选择研究 fault rate：把每个 DRAM device 上第一次观察到的 error message 当作该 device 的 fault occurrence time，后续 error 则用于判断故障类型和模式。

## transient 和 permanent fault

Transient fault 是瞬态故障，不代表器件永久损坏。比如高能粒子击中存储单元造成 bit flip，写入正确数据或者由 scrubber 修正之后，问题就消失了。

Permanent fault 包括 hard fault 和 intermittent fault，分别对应持续出现和反复出现的问题，通常与器件损伤、不稳定或制造缺陷有关。两者并不完全相同，但生产系统只有日志，没有完整的内存访问轨迹，很难判断每一次访问是否都返回错误，因此论文把它们合并处理。

作者利用硬件 scrubber 分类：错误只出现在一个 scrub interval 内，就判为 transient；跨多个 interval 反复出现，就判为 permanent。Cielo 的 DRAM scrub interval 是 24 小时，L2 SRAM 是 10 秒，L3 SRAM 是 129 秒。这个分类依赖日志和 scrub interval，读后面的数据时需要记住这一点。

## DRAM 故障随时间变化

Cielo 的整体 DRAM 数据如下：0.038% 的 DRAM devices 和 1.32% 的 DIMMs 出现 fault，故障率为 40.33 FIT/device。换算到整个 Cielo 系统，大约每 11 小时出现一次 DRAM fault。单个芯片看起来很可靠，放到这么大的系统里，故障就成了常态。

作者发现，DRAM fault rate 随时间下降，主要是 permanent fault rate 下降得快，而 transient fault rate 基本稳定。两条曲线在 Cielo 投入运行约第 14 个月时交叉（对应观测数据的第 9 个月），在 Jaguar 投入运行约第 17 个月时交叉（对应 11 个月观测数据的第 8 个月）。

这与 bathtub curve 的前段相似：制造缺陷、弱器件和早期失效在前期暴露出来，之后 permanent fault 下降，transient fault 占比上升。因此，在这段生命周期里不能简单地认为内存越老故障越多。运维上，早期可以更关注 DIMM replacement 和 weak device screening；后期则需要关注 ECC、scrubbing、checkpoint 和 retry 这些 transient mitigation 手段。

## 供应商差异

Cielo 使用了三个匿名 DRAM vendor，它们的故障率差异相当大：

| Vendor | Fault Rate |
|---|---:|
| A | 73.6 FIT/device |
| B | 41.2 FIT/device |
| C | 18.8 FIT/device |

A 和 C 相差约 `73.6 / 18.8 ≈ 3.9x`，接近 4 倍。细分之后，permanent fault rate 相差约 2.3 倍，transient fault rate 相差超过 6 倍。

采购内存时，单价只是成本的一部分。故障还会带来 replacement labor、downtime、job reruns、checkpoint overhead，以及 uncorrected error 的风险。分析可靠性时也要控制 vendor/device mix，否则供应商分布就可能影响结论。

## DRAM 内部的位置

论文检查了 DRAM 的 row、column 和 bank。这里的 bank 是一个 DRAM device 内部的分区，DIMM 上肉眼看到的黑色芯片则是 device。大致结构如下：

```text
DIMM
 └── DRAM device
      ├── bank 0
      ├── bank 1
      ├── ...
      └── bank 7
```

每个 bank 里有 row 和 column，可以用 `bank + row + column` 定位。作者发现，大多数情况下，DRAM fault 在这些位置上近似均匀分布。

例外是 Vendor A 的 column 0 出现了 transient fault spike。进一步拆分之后，这更像是该 vendor 特有的一种 transient fault mode，不能据此认为所有 DRAM 的 column 0 都容易出问题。

## rack 位置和 vendor mix

Cielo 的低编号 rack 一开始看起来有更高的 DRAM fault rate。这个现象很容易让人想到温度、冷却、电源质量、地板风道或机房布局，但作者接着检查了各 rack 的 vendor mix。

结果是低编号 rack 装了更多 Vendor A，高编号 rack 装了更多 Vendor C；前者的故障率高于后者。按 vendor 拆分 rack fault rate 后，原来的 rack 趋势基本消失。位置和故障率的相关性在这里可以由供应商分布解释，不能直接归因于机房位置。

## SRAM 的海拔和位置效应

接下来是 CPU cache 中的 L2 和 L3 SRAM。观测到的 SRAM fault 超过 98% 是 transient。高能粒子穿过硅时可能产生电荷扰动，超过 cell 的 critical charge 后导致 bit flip；ECC 修正错误之后，器件本身并不一定损坏。

Cielo 所在的 Los Alamos 海拔约 7,300 feet，Jaguar 所在的 Oak Ridge 约 875 feet。高海拔处大气屏蔽较少，宇宙射线诱发的中子通量更高；论文估计 LANL 和 ORNL 的中子通量比约为 4.39 倍。实际观测中，Cielo 的 L2 SRAM transient fault rate 约为 Jaguar 的 2.3 倍，L3 约为 3.4 倍。方向一致，但比例低于 4.39 倍，可能还有 alpha particles 等其他 fault sources 参与。

两个系统还都显示，top-of-rack 的 SRAM fault rate 比 bottom-of-rack 高约 20%。论文讨论了两种可能：一是冷空气从机房地板进入，依次经过底部、中部和顶部 chassis，作者现场测到从底部到顶部温度可增加约 16°C；温度可能影响 SRAM soft error susceptibility。二是上方入射的宇宙射线诱发中子穿过上层硬件时可能发生散射，使下层受到一定遮蔽。

作者没有强行确定原因，认为还需要 heat studies 和 beam studies。相比 DRAM 的 rack 趋势，SRAM 的位置差异有可以进一步检验的物理解释。

## 对其他系统的参考

Cielo 和 Jaguar 都是大型 HPC systems。超算通常有大量节点、高速互连和紧耦合的 MPI 作业，作业运行时间长，也对 checkpoint/restart 敏感。普通云数据中心则更多依靠负载均衡、副本、请求级重试和可替换节点：一台服务器出问题时可以迁移 VM、重启实例或切走流量；超算中一个节点出错，则可能让占用几千节点、运行数天的作业失败或回滚。

这些数字不宜直接搬到普通数据中心，分析方法倒是可以借用：先分清 fault 和 error，把 console log 映射到 physical address、DIMM/device、vendor 和 rack/chassis，再用 device-hours 归一化。分类时区分 transient/permanent，也检查 bit、word、row、column、bank、rank 等故障模式，并控制 vendor、device 和 operational hours。

最后再看位置关联是否成立，是否有物理机制支持。GPU 集群、SSD 故障、网络丢包、云实例可靠性乃至 AI inference error，都可以沿着这个思路检查：异常到底来自故障本身、访问或记录方式，还是某个 subgroup 的分布。
