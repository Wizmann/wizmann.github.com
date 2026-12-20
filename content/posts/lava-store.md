---
title: "论文阅读：LavaStore - 高性能、本地存储引擎的演进"
date: 2025-02-17T00:00:00+08:00
slug: "lava-store"
tags:
  - "论文阅读"
  - "LavaStore"
  - "RocksDB"
math: true
draft: true
aliases:
  - "/lava-store.html"
---

## 背景

LSM-Tree 的写放大是做存储引擎时绕不开的问题。对于大 value，可以使用 KV 分离减少 compaction 时搬运的数据，但 value 本身还需要做垃圾回收。与此同时，在线事务处理和缓存服务对 P99 甚至 P99.99 尾延迟有要求，存储空间和同步写入的开销也要算进成本。

字节跳动在云服务中使用 RocksDB 作为本地存储引擎。针对写入密集负载、存储成本和尾延迟，团队开发了 LavaStore。本文读的是 VLDB 2024 论文 *LavaStore: ByteDance’s Purpose-built, High-performance, Cost-effective Local Storage Engine for Cloud Services*。

按论文发表时给出的数据，LavaStore 在字节跳动内部已有超过十万个生产实例、存储超 100PB 数据，聚合 QPS 超过 20 亿。下面先看它对 KV 分离、日志和文件系统分别做了什么，再看生产环境中的指标。

## LavaKV

RocksDB 的 LSM-Tree 在大规模写入时会带来写放大。BlobDB 之类的 KV 分离方案可以处理大 value，不过 Blob GC 与 SSTable compaction 耦合，回收仍会带来额外 I/O。LavaKV 是针对 RocksDB 定制的 KV 存储层，它允许 Blob GC 独立于 SSTable compaction 执行。这样可以提升写入性能，记录的提升幅度超过 30%。

GC 还要考虑空间占用。例如 ABase 缓存系统要求存储空间开销不超过 6%。LavaKV 根据磁盘使用率调整回收频率，在写放大和空间利用率之间做取舍；例如使用率超过 70% 时触发 GC。

索引方面，LavaKV 使用 Crit-bit Tree（CBT）替代 RocksDB 的 Hash Index。较小的索引可以提高缓存命中率：索引体积减少 40%，缓存命中率提升 18%。

## LavaLog

数据库通常依赖 Write-Ahead Logging（WAL）保证数据持久化。LavaLog 针对 WAL 工作负载设计，使用轻量的日志结构，并优化日志 GC。RocksDB 的 WAF 约为 2，LavaLog 接近 1；日志按时间窗口分段并行回收后，GC 延迟降低 65%。

## LavaFS

同步写入时，Ext4 的 `fsync` 和元数据写入会带来额外开销。LavaFS 是用户态文件系统，使用轻量级日志减少元数据写入，同时绕过内核态文件系统直接管理裸设备。

同步写入的 WAF 从 Ext4 的 6.7 降至 1，`fsync` 延迟减少 80%。

## 生产环境表现

在数据库 veDB/ByteNDB 场景中，平均写入延迟下降 61%，从 12ms 降至 4.7ms；读取延迟下降 16%，从 3.2ms 降至 2.7ms；总体 WAF 降低 24%。

在缓存系统 ABase 中，写入 QPS 提升 87%，峰值达到 120 万 QPS；P99 写入延迟下降 38%，从 45ms 降至 28ms；P99 读取延迟下降 28%。通过混部资源优化，存储成本减少 46%。

在 Flink 流处理场景中，CPU 使用率降低 67%，平均数据存储占用降低 15%。这两项收益分别来自 LavaFS 的零拷贝优化和 CBT 索引压缩。

## 后续方向

GC 的频率和方式可以继续根据读写负载调整。硬件方面，可以探索 ZNS SSDs（Zoned Namespace SSDs），让 Zone 特性与 LavaKV GC 策略配合；也可以探索 SPDK（Storage Performance Development Kit）加速用户态 I/O 栈，目标是将 `fsync` 延迟压缩至 10μs 级。

另外，当前 GC 主要在 KV 层和文件系统层进行。如果能与 SSD 层的 GC 协同，例如向 SSD 控制器提供物理块回收提示，也许可以减少 SSD 内部 GC 开销和整体写放大。

LavaStore 将 KV 分离、WAL 和文件系统分开优化，保留了通用兼容性的考虑。也可以用下面的式子描述模块优化收益与兼容性代价之间的关系：

$$ \text{系统优化收益} = \sum (\text{模块定制化增益}) - \text{兼容性代价} $$

参考：字节跳动基础架构团队，*LavaStore: ByteDance’s Purpose-built, High-performance, Cost-effective Local Storage Engine for Cloud Services*，VLDB 2024。
