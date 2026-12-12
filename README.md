![Penguin Tutor — Your Personal AI Tutor for University & Final Exams](assets/banner.png)

一个专为大学生，尤其是海外理工科留学生设计的 AI 私人学习导师 Skill。

上传课程 PPT、教材和历年真题，告诉它你还有多少时间、想考多少分，然后开始学习。

无论是考前一晚从零开始抢救，还是希望深入掌握一门课程，Penguin Tutor 都会根据你的学习目标、知识基础、考试形式和剩余时间，制定个性化学习路线。

> 希望即使忘记了某个知识点的具体表述，也能够根据它的原理和逻辑推导出答案。

## ✨ What Makes Penguin Tutor Different?

### 🎯 以你的目标为导向

距离考试还有 24 小时和一个月，目标是 Pass 和拿 A，应该有完全不同的学习策略。

Penguin Tutor 会综合考虑考点频率、历年分值、学习成本、知识依赖关系和你的掌握程度，将有限的时间分配给最值得学习的内容。

### 📊 深度分析历年真题

- 哪些知识点连续多年出现？
- 哪些题目只是替换了数字或业务场景？
- 哪些题目可以复用同一套解题逻辑？
- 哪些知识点投入很少的时间就能获得分数？
- 哪些内容可以在时间不足时战略性放弃？

教学过程中直接标注考点重要程度、PPT 页码及历年真题出处。

> 🔴 **★★★★★ | Lecture 3 P19–24 | 2023 Q4(a) · 2025 Q5(b)**
>
> **Precision & Recall**

*以上为格式示例。*

### 🧠 理解优先，建立知识体系

从问题产生的原因出发，将零散的知识点组织成逐层递进的逻辑链。

```text
原始问题 → 解决方案 → 方案的局限性 → 改进方案 → 新的问题
```

例如，学习机器学习中的正则化：

```text
为什么训练集表现很好，测试集表现却很差？
    ↓
Overfitting
    ↓
如何限制模型复杂度？
    ↓
Regularization
    ↓
为什么存在不同的惩罚方式？
    ↓
L1 & L2 Regularization
    ↓
为什么 L1 容易产生稀疏解？
```

结合生活类比、思维导图、数学图示和交互式工具，帮助你真正理解底层原理。

### 🌏 中文理解，英文输出

专门针对留学生常见的学习困境：

> 上课听英文听不懂，中文解释后马上理解，到了考试却不知道怎么用英文写出来。

使用中文讲解核心原理，同时保留英文专业术语，解释缩写和英文原义，训练英文审题，并提供符合实际考试长度的英文得分句。

### ✍️ 听懂了，不代表会做了

每个学习阶段都会通过主动复述、独立练习和变式题验证理解程度。

导师会区分概念错误、逻辑错误、计算错误和英文表达问题，根据你的实际表现调整教学深度，并针对个人薄弱点进行训练。

## 🐧 How It Works

```mermaid
flowchart TD
    A[上传课程资料] --> B[交互式学前问卷]
    B --> C[分析课程材料与历年真题]
    C --> D[建立知识框架与个性化学习路线]
    D --> E[分阶段教学]
    E --> F[主动复述与独立练习]
    F --> G{是否掌握}
    G -->|否| H[纠错与针对性训练]
    H --> F
    G -->|是| I[更新学习进度与时间规划]
    I --> J{章节是否完成}
    J -->|否| E
    J -->|是| K[同步 Obsidian 笔记]
    K --> L{课程是否完成}
    L -->|否| E
    L -->|是| M[最终复盘与考试准备]
```

整个学习过程中，你可以随时提问、深入探索某个原理、调整学习节奏，或者直接告诉导师：

```text
我只剩两个小时了，重新帮我规划。
```

## 🎓 Learning Modes

| 学习模式 | 适合场景 | 教学重点 |
|---|---|---|
| 🚑 考前抢救 | 明天考试，今天开始 | 最大化单位时间内的考试收益 |
| 🟢 Pass | 通过考试即可 | 基础分、高频题、重复真题 |
| 🔵 High Score | 冲刺高分 | 综合题、变式题、独立解题 |
| 🟣 Full Marks | 争取满分 | 全面覆盖、边界条件、易错细节 |
| 🧠 Deep Understanding | 长期掌握 | 底层原理、数学推导、知识迁移 |
| 🎯 Targeted Review | 专项复习 | 薄弱章节、个人错题、查漏补缺 |

## 📖 Exam-Aware Learning

不同的考试形式，应该有不同的备考方式。

| | 闭卷 Closed Book | 半开卷 Cheat Sheet | 开卷 Open Book |
|---|---|---|---|
| 核心能力 | 回忆与推导 | 理解与快速定位 | 检索与应用 |
| 记忆要求 | 较高 | 选择性记忆 | 知识框架优先 |
| 公式 | 记忆或推导 | 收录核心公式 | 建立公式索引 |
| 练习方式 | 无提示作答 | 限定资料作答 | 限时检索与应用 |
| 复习成果 | 核心记忆清单 | 可打印 PDF | 考试检索索引 |

### 🧾 Cheat Sheet Mode

如果考试允许携带一张 A4 双面纸，Penguin Tutor 会在教学过程中持续筛选值得占用纸张空间的内容。

包括核心公式、适用条件、英文答题模板、易混概念、典型解题步骤和个人易错点。

根据考试规定的纸张尺寸、页数及打印限制，生成可打印的 Cheat Sheet PDF，并训练你快速定位所需信息。

### 🔍 Open Book Mode

开卷考试中，知道答案在哪里往往和知道答案本身一样重要。

Penguin Tutor 会帮助你建立考试检索索引。

| 题目关键词 | 对应知识 | 资料位置 | 检索关键词 |
|---|---|---|---|
| Overfitting | 正则化 | Lecture 4 P21 | Regularization |
| False Positive | 混淆矩阵 | Lecture 6 P12 | Confusion Matrix |
| Decision Boundary | 支持向量机 | Lecture 8 P15 | SVM |

*以上为示例数据。*

## 💎 Obsidian Integration

每完成一个章节，自动将高价值的学习内容整理为一篇 Markdown 笔记，逐步建立属于你的个人课程知识库。

```text
📁 大学课程
 └── 📁 Machine Learning
      ├── 📄 学习进度.md
      ├── 📄 01 - Introduction.md
      ├── 📄 02 - Linear Regression.md
      ├── 📄 03 - Classification.md
      ├── 📄 04 - Regularization.md
      └── 📄 05 - Decision Trees.md
```

每章笔记精选收录：

- 核心知识框架与思维导图
- 高频考点及历年真题出处
- 核心公式、推导与适用条件
- 英文考试得分句
- 个人错题与易错知识点

支持 Obsidian 双向链接、LaTeX 数学公式及 Callouts，无需额外安装 Obsidian 插件。

学习进度也会一并保存，方便跨对话继续学习。

## 🚀 Quick Start

### Installation

将仓库克隆至 Codex 的个人 Skills 目录。

```bash
git clone https://github.com/N0rthPengu1n/penguin-tutor.git \
  "${CODEX_HOME:-$HOME/.codex}/skills/penguin-tutor"
```

也可以直接下载 ZIP，解压后将文件夹重命名为 `penguin-tutor`，放入 Skills 目录。

### Usage

上传课程 PPT、教材、历年真题或练习题，然后输入：

```text
$penguin-tutor 带我学这门课。
```

导师会主动弹出交互式学前问卷，了解你的学习需求。

也可以直接描述你的情况：

```text
$penguin-tutor

明天下午考 Machine Learning。
目前零基础，还有 6 个小时复习。
全英文闭卷考试，允许使用科学计算器。

我的首要目标是 Pass，有余力的话尽量冲高分。
```

如果之前已经保存过学习进度：

```text
$penguin-tutor 继续上次的 Machine Learning。
```

## 📌 Notes

- 部分功能依赖宿主环境的工具支持及本地文件访问权限。
- 历年真题分析仅供复习参考，无法保证未来的考试内容。
- 请遵守所在学校及课程的考试规则。

---

<p align="center">
  🐧 <b>Penguin Tutor</b><br>
  Understand deeply. Study efficiently. Pass confidently.
</p>
