# AI agent UI 交互规范设计语言

### AI Agent UI Interaction Design Language

> 让 AI 与人就「界面长什么样、点了会怎样」达成一致的一套命名约定。
> A naming language that lets an AI agent and a human agree on **what a UI looks like** and **what happens when it is touched**.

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

## 现状与边界

- **v3.6 是当前定稿**，中英两版内容对齐。历史版本见 git tag。
- **v3.6 的改动**：容器命名统一为「半角竖线，两侧各留一个半角空格」——`S | 名称`、`R | 名称`、`F | 名称`。v3.5 的无空格写法（`S|名称`）作废。理由是前缀与名字各自成词，图层名在图层树里更容易一眼分读。
- 它是**语言**，但不是编程语言，也不是某个软件的规范。首个实践案例是 SCL 启动器（进行中），但那只是实例之一。
- 适合结构化交互界面（按钮、菜单、面板、多状态控件）；不适合纯插画、海报这类没有交互结构的视觉。
- 仍在演进。

## 许可

[CC BY-NC 4.0](./LICENSE) — 可自由传播、改编，**不可用于商业用途**，须署名。

商用授权暂不开放。如果你的场景涉及商业使用（包含商业产品内部采用、付费服务、商业培训等），请先与作者联系取得书面许可。

---

# English

**What it is.** A UI description language meant to be read by an AI agent as much as by a human. It generates no code and draws nothing; it fixes one thing — a stable naming that records, inside layer names of a design tool, how containers nest, which states an element has, and what a tap leads to.

**The problem.** Natural language leaves three things unsaid: *structure* (which box does "the bottom bar" mean?), *state* (is "turns blue" a second state or a frame between two states?), and *behaviour* (what triggers it, where does it lead, in how many steps?). The language answers each with a container chain, numbered state layers, and a Lead.

**Status.** v3.6 is the current edition; both languages are aligned. v3.6 unifies container naming as `S | Name` — one half-width space on each side of the bar — replacing the unspaced form used in v3.5. It is a language — not a programming language, and not a spec for one product; SCL Launcher is merely its first case in progress.

**License.** [CC BY-NC 4.0](./LICENSE) — free to share and adapt with attribution, **non-commercial only**. Commercial use requires prior written permission from the author.
