# AI Agent UI Interaction Design Language

> A naming language that lets an AI agent and a human agree on **what a UI looks like** and **what happens when it is touched**.
> 让 AI 与人就「界面长什么样、点了会怎样」达成一致的一套命名约定。

|  |  |
|---|---|
| 版本 Version | **v3.6** |
| 日期 Date | 2026-12-02 |
| 作者 Author | Snow Wing |
| 状态 Status | 可用 / Usable — stable draft |
| 许可 License | [CC BY-NC 4.0](./LICENSE)（不可商用 / NonCommercial） |

**中文定稿 → [`spec-zh.md`](./spec-zh.md)**　｜　**English → [`spec-en.md`](./spec-en.md)**

> 中文版为权威解释依据（canonical），英文版是同版本译文；两版同一 commit、同一版本号。出现歧义时以中文为准。
> The Chinese edition is authoritative. The English edition translates the same version and is committed together with it. Where the two differ, the Chinese text governs.

---

## 这是什么

一份**给 AI 看、也给人看**的 UI 描述语言。它不生成代码，也不是画图工具，只规定一件事：用一套固定的命名，把「容器怎么嵌套、一个元素有哪几个状态、点它会引出什么」写进设计软件的图层名里。

写完之后，人和 AI 面对同一份设计文件，读到的是同一件事。

## 它解决什么

用自然语言描述界面，有三处必然说不清的地方：

| 歧义 | 典型症状 | 这套语言的回答 |
|---|---|---|
| **结构歧义** | 「在底部栏加个菜单」——底部栏指哪个框？菜单是独立一块还是按钮里的一部分？ | 容器链：幅 → 区 → 集 → 状态层 |
| **状态歧义** | 「按钮变蓝」——那是它的第二个状态，还是两个状态之间的过渡帧？ | 集内状态层，一态一层，非默认态隐藏 |
| **行为歧义** | 「点了会怎样」——只说得出结果，说不出由谁触发、走到哪、走几步 | 引（Lead）：写在集名里，带目标与顺序 |

## 四个核心概念

| 中文 | English | 一句话 |
|---|---|---|
| 容器链 | Container chain | 幅装区、区装集、集装状态层；「元素」是相对称呼，不占固定层级 |
| 状态 | State | 同一元素的外观差异，收进集（`S` 前缀）内的状态层，编号从 1 起 |
| 引 | Lead | 一切动态变化的表达：`(led "目标" 顺序)`，**是引导，不是引用** |
| 双设计图 | Two designs | 静态图存元素与全部状态；动态图存引与过渡，是通往代码的桥 |

## 语法一眼

```
F | SCL启动器 主界面
    R | 底部 实体栏
        S | SCL菜单 (led "F | SCL启动器 主界面 展开全局菜单")
    R | 主行动区
        S | 启动游戏 (led "self" 1>>2)
```

三类前缀 `F` / `R` / `S` 加半角竖线标容器（`S | 名称`，竖线两侧各留一个半角空格），`led` 标引，`1>>2` 标状态顺序，`self` 指自己，`dcd` 指当前被选定者。**一次引只走一步**，`1>>3` 不成立。

## 怎么读

1. 先读第五章「规范设计语言」，那是全部概念与语法所在。
2. 再读附录 A，一个完整的例子，把概念串起来。
3. 第二章「六步工作流」讲怎么把它用在真实项目里；第一章和第六章是论证，可略。

## 现状与边界

- **v3.6 是当前定稿**，中英两版内容对齐。历史版本见 git tag。
- **v3.6 的改动**：容器命名统一为「半角竖线，两侧各留一个半角空格」——`S | 名称`、`R | 名称`、`F | 名称`。v3.5 的无空格写法（`S|名称`）作废。理由是前缀与名字各自成词，图层名在图层树里更容易一眼分读。
- 它是**语言**，但不是编程语言，也不是某个软件的规范。首个实践案例是 SCL 启动器（进行中），但那只是实例之一。
- 适合结构化交互界面（按钮、菜单、面板、多状态控件）；不适合纯插画、海报这类没有交互结构的视觉。
- 仍在演进。见下方 Open questions。

## Open questions

已知未定、且**已被意识到**的空白（不是遗漏，是尚未收敛）：

1. **多步回退怎么表达。** `返回` 键从 `3 取消` 回到 `1 默认`，按「一次只走一步」须写两条引；是否应承认「回默认」是一种专门动作（如 `q>>1` 或 `rst` 标记），未定。
2. **互斥状态能否同集。** 成功与失败并列在一个按钮的集里，1/2/3 的顺序轴就失效了。倾向判为建模错误（应拆成两个集或两幅），但未写进规范。
3. **无前缀散件能否作为引的目标。** 5.2 允许集引「任意元素」，而 5.3.3 要求目标是含前缀的完整名。`led "栏顶细线"` 是否合法，未定。
4. **引不记录触发方式。** `led` 写清了去哪，没写清怎么触发（点击、侧滑、系统事件）。目前靠「有控件→集引，无控件→幅引」的判据暗中区分。

## 许可

[CC BY-NC 4.0](./LICENSE) — 可自由传播、改编，**不可用于商业用途**，须署名。

商用授权暂不开放。如果你的场景涉及商业使用（包含商业产品内部采用、付费服务、商业培训等），请先与作者联系取得书面许可。

---

# English

**What it is.** A UI description language meant to be read by an AI agent as much as by a human. It generates no code and draws nothing; it fixes one thing — a stable naming that records, inside layer names of a design tool, how containers nest, which states an element has, and what a tap leads to.

**The problem.** Natural language leaves three things unsaid: *structure* (which box does "the bottom bar" mean?), *state* (is "turns blue" a second state or a frame between two states?), and *behaviour* (what triggers it, where does it lead, in how many steps?). The language answers each with a container chain, numbered state layers, and a Lead.

**Core ideas.** `F` / `R` / `S` prefix the three kinds of container (Frame of interface, Region, Set); a Set holds numbered state layers; a Lead is written in the Set's name as `(led "target" order)`; one Lead takes exactly one step, so `1>>3` is invalid. Two design files split the work — the static one records elements and every state, the dynamic one records Leads and transitions, and it is the bridge to code.

**How to read.** Chapter 5 is the language itself; Appendix A works one complete example; Chapter 2 is the workflow. Chapters 1 and 6 argue why it is needed.

**Status.** v3.6 is the current edition; both languages are aligned. v3.6 unifies container naming as `S | Name` — one half-width space on each side of the bar — replacing the unspaced form used in v3.5. It is a language — not a programming language, and not a spec for one product; SCL Launcher is merely its first case in progress. Open questions are listed above and in both editions.

**License.** [CC BY-NC 4.0](./LICENSE) — free to share and adapt with attribution, **non-commercial only**. Commercial use requires prior written permission from the author.
