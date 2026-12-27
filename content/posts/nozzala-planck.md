---
title: "自己做了一把键盘：nozzala plank"
date: 2026-12-24T00:00:00+08:00
slug: "nozzala-planck"
aliases:
  - "/posts/nozzala-plank/"
tags:
  - keyboard
  - DIY
draft: false
math: false
summary: "用两种 10 × 10 cm PCB 拼出一把 64 键键盘：记录 nozzala plank 的拼板、夹心受力设计、画板与制作。"
---

以前做过一把 [ErgoDone](/posts/ergodone/)，不过那次主要是买现成套件回来焊接、组装。这回从 PCB、定位板到外壳全自己画了一遍，打板、打印、焊完做出这把 **nozzala plank**，也算是从客制化票友转正了。

![做好的 nozzala plank 键盘](/images/nozzala-planck/finished-keyboard.webp)

这把键盘说到底是个实验品：一方面想验证手头这颗 STM32 主控能不能带起一把尺寸和按键数都够日常用的键盘；另一方面想把试错成本压到最低，键帽收了二手的，外壳和定位板全靠 3D 打印，连 PCB 也贴着打板最低价门槛来做拆分。

放在 AI 时代，画板子、查芯片资料、调固件都有能搭把手的工具，自己动手做键盘乃至组织个小团购，都比以前容易上手。至于配列，它选了 [Planck](https://www.tryorthokeys.com/olkb) 风格的正交布局（以物理学家马克斯·普朗克命名），不保证顺手，没用过这类键盘的人刚上手多半得重新适应一阵。作为第一把从头到尾自己过手的键盘，写篇记录留个纪念还是挺值的。

## 10 × 10 cm 拼板与飞线

整把键盘一共 64 颗热插拔键，按整板来画尺寸太大、打板费会直接跳上去。在嘉立创打板，10 × 10 cm 以内的规格最便宜，所以我干脆把键盘拆成左、中、右三块小板来拼。

设计阶段的 CAD 装配模型如下，上面的键帽用来看个布局：

![nozzala plank 的 CAD 装配模型](/images/nozzala-planck/assembled-cad.webp)

实际画图时只做了两种 PCB，按 **A–B–A** 排成三块：A 板负责四列（75.00 × 96.80 mm），B 板负责五列（94.05 × 96.80 mm）并把 2u 空格留给中间。两块板都轻松压在 100 × 100 mm 以内。

![三块 PCB 在底壳中的位置，CAD 装配模型](/images/nozzala-planck/pcb-in-case-cad.webp)

左右两块 A 板共用同一份制造文件，焊元件时各取所需就行：左 A 焊上 [STM32F072CBT6](https://www.st.com/resource/en/datasheet/stm32f072cb.pdf) 主控和 Type-C 接口，右 A 只留按键矩阵需要的零件。三块板拼好后，全盘 5 × 13 矩阵仍由左板这颗主控统一扫描。

轴体用了 MX 热插拔轴座，以后换轴不用再动烙铁。三块板之间靠板边对齐的焊孔手工飞线连通，左 A 到中板 B 共 15 根，中板 B 到右 A 共 10 根，行列编号直接印在焊盘旁边。飞线选了 Ø0.40 mm 的单股镀锡铜线，单股比较好焊，线本身也偏软，对微小的震动和小变形比较友好。

为了省得一根根徒手弯线，我还用 PETG 打印了个两件套手压弯线模，由带导向槽的底模和圆头压块组成。铜线放上去按到底模肩面，就能压出统一的小拱形，两脚插进板边孔里能先站住，焊好后也能给拼缝留一点松量。

![手压弯线模剖面示意图：将铜线放在底模上，用圆头压块下压成形](/images/nozzala-planck/wire-bending-jig.webp)

## 避开船壳：整张定位板与受力分析

PCB 拆成三块之后，外壳和固定方式就得绕开常规的**船壳（tray mount）**。船壳的做法是把 PCB 直接用螺丝锁在底壳上，定位板只架在轴体上方，敲击的力会全部传导到 PCB 上。如果是足够厚的整块 PCB 问题不大，但像这种三块板拼起来的非连续结构本身不够刚硬，敲到拼缝附近时一旦受力变形，手感、质量和耐用度都会受影响。

因此我做了一张跨过 A、B、A 三块板的完整定位板，让所有轴体先卡进同一张网格里，再在定位板四边做出 **16 处小舌头**。装配时三块 PCB 先用螺丝锁在底壳上，放上定位板，最后把上壳扣下来夹住四周的小舌头，靠上下两层壳体压紧固定。

![ABA 定位板 CAD 渲染，四边可见用于夹持的 16 处小舌头](/images/nozzala-planck/plate-cad.webp)

![上壳压住定位板小舌头并锁入底壳的 CAD 装配示意](/images/nozzala-planck/plate-clamp-cad.webp)

按下一颗键时，力并不会只压在某一个零件上，而是由轴体、定位板小舌头和锁在底壳上的 PCB 一起分散：

![按键力是怎么被分担的：轴体、定位板小舌头和锁在底壳上的 PCB 一起分散受力](/images/nozzala-planck/force-path.webp)

按下按键时，轴体里的弹簧和外壳会先吃掉并缓冲一部分力，剩下的力再同时往定位板和 PCB 分开走。传到定位板的那部分顺着四边的小舌头直接导进上下壳里；落到 PCB 上的部分，则靠各自的螺丝固定点分摊给底壳。尤其是靠边角的位置，离小舌头很近，大部分力直接被小舌头接走，下方 PCB 边角也就不用跟着硬扛。

材质上，定位板和外壳一样用 FDM 3D 打印的 PETG，厚度做成 1.6 mm，和常规 FR4 定位板的厚度一样。FDM 打印难免比机械加工带一点公差误差，但实际装轴不影响使用。因为 3D 打印的 PETG 偏软、拿在手里就会微微变形，定位板上特意做了加强筋来提高整体的韧性和强度；轴体本身在定位板和 PCB 之间留出了足够高度，加强筋也不会碰上 PCB。不过 PETG 终究没有金属或 FR4 那么硬，手感还是会比硬质定位板略偏软一些。

## 二极管焊盘

第一版板子焊接时，SOD-323 二极管的焊盘（0.60 × 0.45 mm）做得偏小，上加热台回流之后不太容易肉眼看清有没有吃上锡，碰上一端微翘还得逐个返修。

![SOD-323 焊盘尺寸对比：第一版 0.60 × 0.45 mm，修改后 1.00 × 0.60 mm，Diodes Inc. 参考方案 1.35 × 0.65 mm](/images/nozzala-planck/diode-pad-comparison.webp)

后面的版本把每个焊盘拉到 1.00 × 0.60 mm，同时保持锡膏开口大小不变，让焊点多露出一截方便观察上锡情况，也更容易看出有没有立碑、留出烙铁补焊的位置。这个尺寸是我自己取的折中值，各家手册的参考并不统一：[Diodes Inc. 的示例](https://assets.rs-online.com/image/upload/v1699542858/Datasheets/89b61dd5ee421ef1e70d8103831fe849.pdf)更长，[NXP 的回流焊参考](https://datasheet.datasheetarchive.com/originals/crawler/breadboard-adapters.com/ae65ba7dbb46f4d9b017eefce5eea1b9.pdf)则更短。

## 配列和固件

市面上常见的正交网格主要有几个档位：最经典的 40% [Planck](https://www.tryorthokeys.com/olkb) 是 **4 × 12**（47 或 48 键），没有独立数字行；加一行数字变成 50% 的 **Preonic** 则是 **5 × 12**（59 或 60 键）；再往大走就是凑成标准 60% 壳宽的 **XD75 / ID75**（**5 × 15**，75 键）。

我这把 **5 × 13（64 键）** 刚好卡在 Preonic 和 XD75 中间。其实只是比 Preonic 多出一列，但这一列正好把数字行末尾的 `\` 与 `Bksp`、字母区右侧的 `[ ]` 和 `'`、以及右 `Shift` 和 `Del` 都留在了基础层，既不用切层找括号，也不用像 15 列那样把键盘拉得太宽，还顺手凑出了 `4 + 5 + 4` 的对称拼板。

为了日常输入顺手，2u 空格两侧各放了一个切层键。固件用了 [Vial](https://get.vial.today/)，平时想改键位直接在客户端里调就行。

选 Vial 主要是图省事。它把键盘定义直接放进固件里，连上客户端就能自动读到，自己做着玩的键盘无须专门注册。换成 VIA 的话，想让客户端自动识别新键盘需要把定义提交到[键盘仓库](https://www.caniusevia.com/docs/specification/)；自用也可以在 Design 页面手动加载 JSON。

协议上，Vial 禁用的是 VIA 里读取实时开关矩阵状态的接口，减少通过这一接口监听按键的风险，动态键位配置依然可以正常读写。修改宏这类敏感操作，还能通过可选的[解锁机制](https://get.vial.today/docs/security.html)来保护。

基础层尽量贴近常规按键习惯：

![nozzala plank 的基础层键位图](/images/nozzala-planck/base-layer.webp)

导航层把方向键放在 `H`、`J`、`K`、`L` 的位置，Home、End 和翻页键也一起挪到了这一层：

![nozzala plank 的导航层键位图](/images/nozzala-planck/navigation-layer.webp)

F1 到 F12 则收进了另一层：

![nozzala plank 的功能键层键位图](/images/nozzala-planck/function-layer.webp)

三块板接好能正常打字，主控这场小实验也算交差了。至于这套正交配列最后自己能用得多习惯，只能边敲边看了。
