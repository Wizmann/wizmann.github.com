---
title: "[TL;DR] 论文阅读：Autopilot - 自动化数据中心管理"
date: 2023-12-22T23:32:00+08:00
slug: "tl-dr-autopilot-automatic-data-center-management"
tags:
  - "Autopilot"
  - "Data Center"
  - "Data Center Management"
aliases:
  - "/tl-dr-autopilot-automatic-data-center-management.html"
---

## 概述

Autopilot是微软用于运营大规模网络服务的数据中心自动化基础架构，目标是降低运营和资本支出。它负责软件配置和部署、系统监控，以及软件和硬件故障的修复；具体策略则由应用决定，例如哪些机器运行哪些软件，以及如何定义和检测需要修复的故障。

数据中心使用大量商品级计算机，故障是常态。Autopilot采用非拜占庭故障模型，处理硬件故障、软件缺陷和网络问题等常规故障；设计上也倾向于简单、容错的方案，以便维护大型系统。

## 系统概览

![image.png](https://github.com/Wizmann/assets/blob/master/wizmann-pic/image_1703238379499_0.png?raw=true)

Autopilot在强一致性和弱一致性之间做了区分：前者简化状态管理，后者有利于可用性。Device Manager是强一致性分布式状态机，保存系统应处于的状态（ground truth）以及更新状态的逻辑，通常部署在5至10台计算机上。副本之间使用Paxos达成一致，并通过批处理更新平衡延迟和吞吐量。

其他组件作为“卫星服务”，按需惰性同步Device Manager的状态。卫星服务发现故障或不一致时，将问题报告给Device Manager，由后者综合信息决定下一步行动。Device Manager更新状态后会通知卫星服务，后者也会通过心跳拉取最新状态。更新不一定立即传播，但系统会最终达到一致。

## 底层服务

机器使用稳定的Windows Server镜像，其中包含Autopilot配置文件和服务。Provisioning服务通过DHCP和网络引导发现新接入的机器，再根据Device Manager的信息决定要运行的操作系统和二进制程序。

应用部署按机器类型保存配置文件和应用二进制文件。部署新代码时，以Scale unit为单位更新或回滚各机器类型的配置。

## 自动修复

自动修复采用较小的故障检测和恢复模型，以节点或交换机为单位，不处理特定进程的错误。修复操作只有Reboot、ReImage和Replace三种，因此Autopilot不需要对错误归因，也不需要为各种原因编写对应的处理逻辑。

看门狗检测指定属性并向Device Manager报告故障。Device Manager集中控制自动修复，也限制同时进行修复的机器数量。

![image.png](https://github.com/Wizmann/assets/blob/master/wizmann-pic/image_1703254394216_0.png?raw=true)

## 监控与IndexServing

监控服务记录性能计数器和日志，收集服务组成分布式集合和聚合树。

论文以Windows Live Search的IndexServing为例，介绍应用如何与Autopilot配合保持高可用。面向用户的服务有高可用和低延迟要求，因此还需要在基础组件之上增加定制的容错层：使用load balancer和定制监控服务探测失效或运行缓慢的节点，并将结果报告给Autopilot。

## 经验

关键配置文件需要做checksum检查，避免人工失误（例如部署了调试时临时修改的配置）和其他意外。网络同样不可靠：TCP/IP checksum较弱，需要应用层的额外检查；网络硬件翻转数据流中的bit也可能导致大量重试，或者产生未被网络层检测到的数据错误。

节点有时不会停止工作，只是运行得异常缓慢，这和失败停止故障一样需要及时检测。自动化系统还需要节流和负荷削减：故障检测要区分节点失效与过载，简单地移除节点可能引发级联故障，最终影响整个系统。

[论文：Autopilot: automatic data center management](https://www.semanticscholar.org/paper/Autopilot%3A-automatic-data-center-management-Isard/a531d33efc600a8770316db71dc06a7599f9547a)
