---
title: "[tl;dr] 论文阅读：Rarest First and Choke Algorithms Are Enough"
date: 2023-12-08T00:00:00+08:00
slug: "tl-dr-Rarest-First-and-Choke-Algorithms-Are-Enough"
tags:
  - "BitTorrent"
  - "Distributed System"
aliases:
  - "/tl-dr-Rarest-First-and-Choke-Algorithms-Are-Enough.html"
  - "/tl-dr-rarest-first-and-choke-algorithms-are-enough.html"
---

## 基本概念

BitTorrent把文件拆成多个piece，在参与下载的peer之间传输。还在下载的peer叫leecher，下载完成后继续分享的叫seeder。Rarest First决定先请求哪些piece，Choking则决定向哪些peer上传。

## Rarest First

每个peer根据已连接的peer所拥有的piece，优先请求其中最稀有的块。下载过程中，peer不断更新这些信息，调整请求顺序。这样稀有块可以尽早传播，减少下载接近完成时找不到最后几个piece的情况；不同peer持有不同的块，也更容易相互交换。

论文用种子的熵描述piece在peer之间的分布。理想熵下，piece在leecher之间均匀分布，各个leecher都有其他人需要的块。冷启动时，Rarest First优先传播稀有块；进入稳定态后，它继续维持piece的多样性，减少某个块成为瓶颈的机会。这也有助于缓解下载末期的“最后一块”问题。

## Choking

Peer会定期选择哪些连接处于unchoked状态。被choke的peer不能从该peer接收文件数据；处于unchoked状态的peer则可以交换数据。选择时会参考从对方收到数据的速率，倾向于向提供数据的peer上传，这是一种tit-for-tat策略，也增加了只下载不上传的free rider获取数据的难度。

为了发现新的交换对象，客户端还会定期随机unchoke一个peer，即使双方之前没有交换过数据或交换表现不佳。限制同时上传的对象也有助于管理带宽。

严格的tit-for-tat要求双方交换的数据相当：如果A从B下载的数据少于B从A下载的数据，A就拒绝继续分享。这在动态或非对称网络中可能效率不高，还可能浪费空闲资源。

## 为什么说“已经足够了”

> 因为这是一门实验科学。

论文对比了新旧两版choking算法（尤其是seeder侧的策略）：旧版主要看peer的下载速度，而不是上传贡献。少数上传快的leecher可能占据大量带宽，不利于piece分布；下载快的free rider也可能拿到超过其贡献的回报。改成更宏观的指标（例如整体上传贡献）后，能更好地适应网络变化。

新版算法中，上传快的leecher获得的下载速度高于上传慢的leecher，形成近似的对等关系。Seeder则给每个leecher相同的服务时间。这样piece可以更均匀地分配给其他peer，在冷启动时更有弹性，也更能抵抗free rider。

[论文：Rarest First and Choke Algorithms Are Enough](http://conferences.sigcomm.org/imc/2006/papers/p20-legout.pdf)
