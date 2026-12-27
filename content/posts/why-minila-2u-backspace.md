---
title: "为什么 Minila（2u-backspace）是世界上第二好的键盘配列"
date: 2026-12-26T23:58:00+08:00
slug: "why-minila-2u-backspace"
tags:
  - keyboard
  - DIY
  - VIA
draft: true
math: false
summary: "把标准 ANSI 60% 的 2u Backspace 和 Filco Minila 的独立方向键、3u 短空格双拇指切层拼在一起，得到一把不丢主输入区手感、又能手不离主行完成全部编辑的 66 键方案。"
---

上来先叠个甲。正如那句广为流传的名言所说：

> “一千个人眼里有一千个哈利波特。”

键盘配列向来是玄学重灾区，有人离了分体正交活不了，有人觉得 104 键全尺寸才踏实。所以“世界上第一好的键盘配列”，永远只能是**最适合你自己的那一把**。

但如果把“个性化偏执”先放一边，在所有兼顾体积、泛用性和输入效率的量产与客制化小配列里选一个第二名，我会毫不犹豫投给 **Minila（2u-backspace）**。

它本质上是把经典 Filco Majestouch Minila 和标准 ANSI 60% 各自最顺手的那半截拼到了一起：保留 15u × 5u 的 60% 小机身、独立倒 T 方向键和 `3u` 短空格两侧的双拇指键，同时把原版 Minila 右上角那个让人别扭的分裂退格改回标准 `2u Backspace`（整盘 66 键）。

![三种 60% 配列对比：标准 GH60（61 键）、原版 Filco Minila（67 键）与 Minila 2u-backspace（66 键）](/images/why-minila-2u-backspace/layout-comparison.svg)

## 为什么是它

Minila（2u-backspace）最讨喜的地方，在于它虽然把体积压到了 60%，日常用起来却没有“为了小而硬砍”的局促感。

首先是**主输入区几乎零缩水**。数字行 `1–0`、减号等号、括号引号斜杠，全部老老实实待在标准 ANSI 的原位上；右上角还原成 `2u` 整颗 Backspace 之后，连最后一点退格误触 `~` 键的风险也一并抹平了。从全尺寸或者 87 键切过来，日常打字和敲代码几乎不用重新找标点，配键帽也比原版分裂退格的 Minila 省心不少（原版美式 67 键为了塞下 `Esc` 和分裂退格，把 `1u` 波浪号插在了退格左边）。

其次是**保留了独立倒 T 方向键**。不少标准 GH60 用户平时写代码全靠组合键，真打开个需要频繁按方向键的小游戏或者老程序就得犯难：临时单手按 `Fn + WASD` 或 `Fn + HJKL` 都很别扭，改成 `Tap` 复合键又容易在快速打字时误触发。Minila 靠把左 `Shift` 缩成 `2u`、右 `Shift` 缩成 `1u`，硬是在 15u 宽度里给 `↑ ↓ ← →` 和 `Del` 留出了一块互不干扰的实体地盘，游戏和日常浏览都能直接上手。

最重要的一点，是**歪打正着换来了“双拇指切层”**。

短空格配两侧功能键，最早源自日本 JIS 键盘为了塞下「無変換 / 変換 / かな」的本土设计。Filco 把这个思路带到 60% 的 Minila 上，在 `3u` 空格左右各放了一颗 `1.25u` 的 `Fn` 键。当年他们大概只是想让“左右手都能方便按 `Fn`”，但放到今天支持 QMK / VIA 的可编程 PCB 上，这两颗键的价值彻底变了。

![GH60 单边缘 Fn 与 Minila 双拇指切层手势对比](/images/why-minila-2u-backspace/thumb-vs-edge-fn.svg)

对比一下标准 GH60（Default 60%）就能看出来：GH60 只有一个 `Fn`，还缩在右下角的边缘位置。想切层的时候，右手小指必须往右下角外撇，整只右手跟着离开 `J K L ;` 主行，别说单手盲操了，双手组合按起来手腕也得跟着拧一下。

Minila 则把两颗 `1.25u` 键直接送到了左右大拇指的自然落点底下。日常打字时大拇指本来也只负责敲空格，工作量最轻；把 `MO(1)` 和 `MO(2)` 分给左右大拇指之后，切层动作只需要拇指微微内收，其余八根手指可以稳稳停在 `A S D F` 和 `J K L ;` 上一动不动。

## 四个避不开的缺点

当然，世界上第二好的配列也不是没有代价。15u 的物理宽度摆在那里，省出来的每一颗键都是从别处匀出来的，下面这四个缺点绕不开：

1. **没有独立的 `Esc` 键位置**。砍掉 F 区之后，左上角只剩一个位置，要么让 `Esc` 和 `` ~ / ` `` 抢地盘，要么把 `Esc` 挪走。不过对 Vim 用户来说，把 `Esc` 映射到 `CapsLock` 原本就是日常操作——顺手把 `` ~ / ` `` 留回左上角，省得打反引号或路径时再去切层，对我反而不是问题。
2. **右 `Shift` 太小，容易按偏**。为了给 `↑` 和 `Del` 让路，左 `Shift` 从 `2.25u` 缩到 `2u`（这还会连带让 `Z–/` 整行比标准 ANSI 偏左 `0.25u`），右 `Shift` 更是直接从 `2.75u` 砍成 `1u`，紧挨着就是 `↑`。在标准 ANSI 上练过盲打、习惯用右手小指拍右 `Shift` 的人，刚切过来很容易按偏甚至误触方向键，需要一段时间适应。
3. **实体辅助功能键太少**。键盘上找不到独立的 `F1–F12`，也没有 `Home / End` 和 `PgUp / PgDn`。但这恰恰是双拇指切层的强项：与其每次跳转行首行尾都把右手抬起来去右上角摸导航键，不如左拇指一按直接在主行搞定，习惯之后手腕的活动量反而更小。
4. **键帽很难一套配齐**。`2u` 左 `Shift`、`1.75u` 左 `Ctrl`、`3u` 空格外加多出来的两颗 `Fn` 键，都不在普通标准键帽的覆盖范围里。除非去蹲专门带冷门增补的大全套，否则通常只有两个妥协办法：单买增补键帽，但很难凑出主题一致的整套观感；或者干脆用无刻键帽，再拿同尺寸的 `Ctrl`、`Alt`、`Win` 等按键凑数补位。

## 我现在的键位设计（VIA）

我现在用的板子是支持多配列焊接的 **YMDK YD60MQ**，配合 VIA 改键，总共分了四层。基础层保持最大程度的 ANSI 习惯，把所有高频辅助键都收进左右拇指分别触发的两个主层里。

![我的 VIA 基础层（Layer 0，YMDK YD60MQ）](/images/why-minila-2u-backspace/my-layer0-base.svg)

在 **Layer 0（基础层）** 上，只做了几处贴合自己习惯的调整：`CapsLock` 位置直接放 `Esc`，左上角保留 `` ~ / ` ``；右上角用标准 `2u Backspace`；`3u` 空格左边放 `MO(2)`，右边放 `MO(1)`，右侧 `App` 旁边那颗 `1u` 留给低频的 `MO(3)`。

![Layer 1（右拇指 MO(1)）：F1–F12 与主行数字](/images/why-minila-2u-backspace/my-layer1-fkeys-nums.svg)

按住右拇指的 **`MO(1)` 进入 Layer 1**。除了把数字行顺理成章地变成 `F1–F12` 之外，我还把 `1–0` 原样搬了一套到 `A–;` 主行，把 `-` 和 `=` 放在了 `V` 和 `B` 上。平时写代码需要频繁敲数字或者按住 `Shift` 打 `!@#$%^&*()` 时，手指不用往上越过一整排字母去够数字行，右拇指一扣就能在原地完成输入。

![Layer 2（左拇指 MO(2)）：主行导航与编辑](/images/why-minila-2u-backspace/my-layer2-nav.svg)

按住左拇指的 **`MO(2)` 进入 Layer 2**，专门负责光标导航和行内编辑。右手顺着 Vim 的肌肉记忆把 `H J K L` 设成 `← ↓ ↑ →`，上面顺手放了 `PgUp`（`U`）和 `Ins`（`I`），下面 `M` 放了 `App`；左手则借用 Emacs / 终端快捷键的直觉：`A` 是 `Home`、`E` 是 `End`、`D` 是 `PgDn`、`X` 是 `Del`。哪怕平时键盘右下角已经有了实体方向键，写长文本或改代码时手依然不用挪窝。

至于右下方那颗 **`MO(3)` 触发的 Layer 3**，只放了 `RGB_TOG`、灯效模式切换、亮度、色调和速度之类的底灯控制（完整键位见下方配置），平时调好基本不会再去碰，放在最靠外的位置刚好防误触。

<details>
<summary>完整 VIA JSON 配置（YMDK YD60MQ，可直接导入）</summary>

```json
{
  "name": "YMDK YD60MQ",
  "vendorProductId": 1498243149,
  "macros": ["", "", "", "", "", "", "", "", "", "", "", "", "", "", "", ""],
  "layers": [
    [
      "KC_GRV",
      "KC_1",
      "KC_2",
      "KC_3",
      "KC_4",
      "KC_5",
      "KC_6",
      "KC_7",
      "KC_8",
      "KC_9",
      "KC_0",
      "KC_MINS",
      "KC_EQL",
      "KC_GRV",
      "KC_BSPC",
      "KC_TAB",
      "KC_Q",
      "KC_W",
      "KC_E",
      "KC_R",
      "KC_T",
      "KC_Y",
      "KC_U",
      "KC_I",
      "KC_O",
      "KC_P",
      "KC_LBRC",
      "KC_RBRC",
      "KC_BSLS",
      "KC_NO",
      "KC_ESC",
      "KC_A",
      "KC_S",
      "KC_D",
      "KC_F",
      "KC_G",
      "KC_H",
      "KC_J",
      "KC_K",
      "KC_L",
      "KC_SCLN",
      "KC_QUOT",
      "KC_NUHS",
      "KC_ENT",
      "KC_NO",
      "KC_LSFT",
      "KC_NUBS",
      "KC_Z",
      "KC_X",
      "KC_C",
      "KC_V",
      "KC_B",
      "KC_N",
      "KC_M",
      "KC_COMM",
      "KC_DOT",
      "KC_SLSH",
      "KC_RSFT",
      "KC_UP",
      "KC_DEL",
      "KC_LCTL",
      "KC_LGUI",
      "KC_LALT",
      "MO(2)",
      "KC_NO",
      "KC_NO",
      "KC_NO",
      "KC_SPC",
      "MO(1)",
      "KC_APP",
      "MO(3)",
      "KC_LEFT",
      "KC_DOWN",
      "KC_RGHT",
      "KC_NO"
    ],
    [
      "KC_TRNS",
      "KC_F1",
      "KC_F2",
      "KC_F3",
      "KC_F4",
      "KC_F5",
      "KC_F6",
      "KC_F7",
      "KC_F8",
      "KC_F9",
      "KC_F10",
      "KC_F11",
      "KC_F12",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_NO",
      "KC_TRNS",
      "KC_1",
      "KC_2",
      "KC_3",
      "KC_4",
      "KC_5",
      "KC_6",
      "KC_7",
      "KC_8",
      "KC_9",
      "KC_0",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_NO",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_MINS",
      "KC_EQL",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_NO",
      "KC_NO",
      "KC_NO",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_NO"
    ],
    [
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_END",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_PGUP",
      "KC_INS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_NO",
      "KC_TRNS",
      "KC_HOME",
      "KC_TRNS",
      "KC_PGDN",
      "KC_TRNS",
      "KC_TRNS",
      "KC_LEFT",
      "KC_DOWN",
      "KC_UP",
      "KC_RGHT",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_NO",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_DEL",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_APP",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_NO",
      "KC_NO",
      "KC_NO",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_NO"
    ],
    [
      "RGB_TOG",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "RGB_M_P",
      "RGB_M_B",
      "RGB_M_R",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "RGB_SPD",
      "RGB_SPI",
      "RGB_HUD",
      "RGB_HUI",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "RGB_VAD",
      "RGB_MOD",
      "RGB_VAI",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "KC_TRNS",
      "RGB_SAD",
      "RGB_RMOD",
      "RGB_SAI",
      "KC_TRNS"
    ]
  ],
  "encoders": []
}
```

</details>

把桌面占用压到 60%、保留标准 ANSI 的打字习惯与独立方向键，再靠双拇指切层把功能区和导航拉回主行——如果还没遇到非换不可的本命配列，Minila（2u-backspace）基本就是那个能让你踏实敲很久的选择。
