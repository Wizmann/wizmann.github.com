---
title: "自己做了一把键盘：nozzala plank"
date: 2026-12-24T00:00:00+08:00
slug: "nozzala-plank"
tags:
  - keyboard
  - DIY
draft: false
math: false
summary: "用两种 PCB 拼出一把键盘：记录 nozzala plank 的设计、打样和制作。"
---

以前做过的 [ErgoDone](/posts/ergodone/)，主要是把现成的零件焊接、组装起来。这次从 PCB 到外壳都自己设计了一遍，打板、焊接，最后做出了一把键盘，叫 nozzala plank。下面是 CAD 装配模型，键帽用于展示布局。

![nozzala plank 的 CAD 装配模型，键帽用于展示布局](/images/nozzala-plank/assembled-cad.webp)

这把键盘首先是个实验：试试手头的主控能不能带起一把尺寸和按键数量足以用于日常输入的键盘。它采用了 Plank 风格的正交配列，不保证好用；没用过这类键盘的人刚上手可能会觉得很难用，需要重新练习。

键帽是二手的，外壳是 3D 打印的，能省则省。不过这是第一把从设计到制作都自己动手的键盘，还是值得写篇博客纪念一下。

## 用小板拼一把键盘

为了控制打板成本，我把键盘拆成了三块 PCB，左右各一块，中间一块。左右板共用同一种设计，所以实际只需要画两种板，每块都能放进 100 × 100 mm 的范围。下图是三块板在底壳中的 CAD 装配模型。

![三块 PCB 在底壳中的位置，CAD 装配模型](/images/nozzala-plank/pcb-in-case-cad.webp)

左右板各负责四列，中间板负责五列，空格键也放在中间板上。左板安装主控和 USB 接口，右板只装按键矩阵需要的零件。主控用的是 [STM32F072CBT6](https://www.st.com/resource/en/datasheet/stm32f072cb.pdf)，三块板拼起来后仍由它负责扫描按键。

三块板之间用飞线连接：左板到中板 15 根，中板到右板 10 根。板边的孔位对齐，行列编号也印在旁边，焊的时候照着接就行。键盘用的是 MX 热插拔轴座，换轴不用重新焊接。

## 二极管焊盘

第一版板子回流焊之后，二极管的焊接情况不容易看清，碰上翘起来的还得返修。后来我把焊盘加长，宽度保持不变，方便检查和补焊。修改后每个焊盘的尺寸为 1.00 × 0.60 mm。

下图左右两侧都是修改后的焊盘，尺寸相同：

![修改后的二极管焊盘，左右为相同尺寸的 PCB 渲染图](/images/nozzala-plank/diode-pads-cad.webp)

## 配列和固件

这把键盘保留了数字行，空格两侧各放了一个切换层的按键。固件使用 [Vial](https://get.vial.today/)，可以通过客户端调整键位。

基础层是这样：

![nozzala plank 的基础层键位图](/images/nozzala-plank/base-layer.webp)

导航层把方向键放在 `H`、`J`、`K`、`L` 的位置，Home、End 和翻页键也放在这一层：

![nozzala plank 的导航层键位图](/images/nozzala-plank/navigation-layer.webp)

F1 到 F12 则放在另一个层里：

![nozzala plank 的功能键层键位图](/images/nozzala-plank/function-layer.webp)

三块板接好，能正常打字，主控实验就算有了个结果。至于这套配列自己能用得多习惯，还得再用一段时间看看。
