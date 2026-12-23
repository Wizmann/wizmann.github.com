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

以前做过一把 [ErgoDone](/posts/ergodone/)，不过那次主要是买现成套件回来焊接、组装。这回从 PCB 到外壳全自己画了一遍，打板、打印、焊完做出这把 nozzala plank，也算是票友转正了。

![做好的 nozzala plank 键盘](/images/nozzala-plank/finished-keyboard.webp)

这把键盘说到底是个实验品：手头这颗主控能不能带起一把尺寸和按键数都够日常用的键盘，得拼出来试过才知道。配列选了 Plank 风格的正交布局，不保证顺手。没用过这类键盘的人刚上手大概会觉得很难用，多半得重新适应一阵。

键帽收的是二手的，外壳也是 3D 打印的，能省则省。放在 AI 时代，画板子、查资料、调固件都多了能搭把手的工具，感觉自己动手做键盘乃至组织团购，都比以前容易上手。作为第一把从头到尾自己过手的键盘，写篇短文留个纪念还是挺值的。

设计阶段的 CAD 装配模型长这样，上面的键帽用来看个布局：

![nozzala plank 的 CAD 装配模型](/images/nozzala-plank/assembled-cad.webp)

## 用小板拼一把键盘

为了压低打板成本，我把整把键盘拆成了左、中、右三块小板。左右两块共用同一种设计，所以实际只需要画两种 PCB，每块都能放进 100 × 100 mm 的范围里。

![三块 PCB 在底壳中的位置，CAD 装配模型](/images/nozzala-plank/pcb-in-case-cad.webp)

左右板各负责四列，中间板负责五列，空格键也放在中间板上。虽然左右板画的是同一张图，装器件时各取所需就行：左板把主控和 USB 接口焊上，右板只留按键矩阵需要的零件。主控用的是 [STM32F072CBT6](https://www.st.com/resource/en/datasheet/stm32f072cb.pdf)，三块板拼起来后仍由它统一扫描按键。

轴体用了 MX 热插拔轴座，之后想换轴不用再动烙铁。三块板之间靠手工飞线连通，左板到中板 15 根，中板到右板 10 根。板边留好了对齐的孔位，行列编号也印在旁边，焊的时候照着接就行。

为了省得一根根徒手弯线，我还用 PETG 3D 打印了个手压弯线模，由带槽的底模和圆头压块两部分组成。把铜线放上去压一下，就能弯出整齐的小拱形，既方便插进板边的孔里，也能给拼缝留一点松量。

手压过程大致如下面的剖面示意图所示，左边放线，右边是压下去之后的样子：

![手压弯线模剖面示意图：将铜线放在底模上，用圆头压块下压成形](/images/nozzala-plank/wire-bending-jig.webp)

## 二极管焊盘

第一版二极管焊盘做得比较小，回流焊之后不太容易看清有没有上锡，碰上翘起来的还得返修。后来我把焊盘加长、加宽，让焊点多露出一点，方便肉眼检查上锡情况，也更容易看出元件有没有立碑。

![SOD-323 焊盘尺寸对比：第一版 0.60 × 0.45 mm，修改后 1.00 × 0.60 mm，Diodes Inc. 参考方案 1.35 × 0.65 mm](/images/nozzala-plank/diode-pad-comparison.webp?v=060x045)

改后的尺寸是我自己选的折中值。SOD-323 的推荐尺寸并不只有一种：[Diodes Inc. 的这份示例](https://assets.rs-online.com/image/upload/v1699542858/Datasheets/89b61dd5ee421ef1e70d8103831fe849.pdf)比我画的更长，[NXP 的回流焊参考](https://datasheet.datasheetarchive.com/originals/crawler/breadboard-adapters.com/ae65ba7dbb46f4d9b017eefce5eea1b9.pdf)则更短。

## 配列和固件

为了日常输入顺手，这把键盘保留了数字行，空格两侧各放了一个切层键。固件用了 [Vial](https://get.vial.today/)，平时想改键位直接在客户端里调就行。

选 Vial 主要是图省事。它把键盘定义直接放进固件里，连上客户端就能自动读到，自己做着玩的键盘无须专门注册。换成 VIA 的话，想让客户端自动识别新键盘需要把定义提交到[键盘仓库](https://www.caniusevia.com/docs/specification/)；自用也可以在 Design 页面手动加载 JSON。

协议上，Vial 禁用的是 VIA 里读取实时开关矩阵状态的接口，减少通过这一接口监听按键的风险，动态键位配置依然可以正常读写。修改宏这类敏感操作，还能通过可选的[解锁机制](https://get.vial.today/docs/security.html)来保护。

基础层尽量贴近常规按键习惯：

![nozzala plank 的基础层键位图](/images/nozzala-plank/base-layer.webp)

导航层把方向键放在 `H`、`J`、`K`、`L` 的位置，Home、End 和翻页键也一起挪到了这一层：

![nozzala plank 的导航层键位图](/images/nozzala-plank/navigation-layer.webp)

F1 到 F12 则收进了另一层：

![nozzala plank 的功能键层键位图](/images/nozzala-plank/function-layer.webp)

三块板接好能正常打字，主控这场小实验也算交差了。至于这套正交配列最后自己能用得多习惯，只能边敲边看了。
