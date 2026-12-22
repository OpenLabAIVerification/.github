# OLAV：AI 验证开放实验室

[English](https://github.com/OpenLabAIVerification) | **简体中文**

**欢迎你！** OLAV（Open Lab for AI Verification）是一个开源协作社区。我们想回答一个简单却重要的问题：**AI 系统和 AI 算力实际上做了什么，能不能由第三方来检验？**

来自多个团队的伙伴在这里公开基准测试、实验、原型和攻击方法。每一项结果都附上证据，没有成功的尝试也一样公开。

今天，AI 的能力有公开的基准，人人都能看到它在进步。可是，一个模型或一座数据中心究竟是怎样被使用的，第三方大多还无从查证。我们希望验证技术也能取得看得见的进步：成本更低，速度更快，更难被欺骗，而且测量方法对所有人公开。

这件事关系到每一个人，也需要全世界一起来做。无论你在哪里，用什么语言工作，这里都有你的位置。**欢迎直接用中文提 issue、参与讨论。**

> 本页由 AI 协助翻译，术语仍在校对。如果你发现哪里译得不准确、不自然，欢迎[提交修改](https://github.com/OpenLabAIVerification/.github/edit/main/profile/README.zh-CN.md)。这就是一份很棒的首次贡献。内容如与英文版有出入，以各项目仓库为准。

## 项目

### 基准测试

| 仓库 | 研究问题 | 当前进展 |
|---|---|---|
| [inference-proofs](https://github.com/OpenLabAIVerification/inference-proofs) | 证明一条回复确实来自事先承诺（commit）的模型，需要多大代价？每个证明又究竟证明了什么？ | v1.0 已发布，见 [inferenceproofs.ai](https://www.inferenceproofs.ai)：在 NVIDIA H200 上测量了 Llama 4 Maverick 上的 FlashProve、Llama 3.1 8B 上的 SASH，以及 GPT-2 上的 zkvm-inference 和 DeepProve，并与普通推理服务对照。只在同一模型内排名，不跨模型比较。 |
| [workload-detectors](https://github.com/OpenLabAIVerification/workload-detectors) | 已知一批 AI 算力申报的工作负载，检测器能在多大程度上发现还运行了未申报的工作？隐藏它的最低成本是多少？ | 项目框架已搭好 |

### 实验

| 仓库 | 研究问题 | 当前进展 |
|---|---|---|
| [poc-memory-exhaustion](https://github.com/OpenLabAIVerification/poc-memory-exhaustion) | 验证者能否判断，加速器的显存确实被所申报的工作负载占满？ | 在一块 H100 上完成了 1 GiB 和 10 GiB 的限时挑战。延迟可以区分不同的实现；如何给出显存占用量的界，仍是开放问题。 |
| [PoE_experiments](https://github.com/OpenLabAIVerification/PoE_experiments) | 同一个问题，但把所服务模型自身的权重作为被挑战的显存内容，并不断轮换，使压缩副本的重建代价很高 | 在一块 H100 上用 Qwen3 8B 和 32B 测量了轮换成本、可检测性和限时挑战。开放问题已列出。 |
| [poc-provable-friendly-llm-design](https://github.com/OpenLabAIVerification/poc-provable-friendly-llm-design) | 能否把大语言模型中的非线性函数换成分段多项式而不损失质量？换完之后是否更容易证明？ | 暂告一段落。在 Gemma 4 12B 和 Qwen3.6-35B-A3B 上未检测到准确率变化。在 Qwen 上，查找表的效果同样好，且估计所需查找次数约为前者的 1/2.9。尚未生成证明。 |
| [poc-proof-useful-work](https://github.com/OpenLabAIVerification/poc-proof-useful-work) | Pearl 的有用工作量证明，其证明者和验证者在一块 H100 上的成本是多少？ | 实验方案已提出，并附有一个开放问题：Pearl 所用量化低秩噪声的困难性 |
| [poc-economic-setback](https://github.com/OpenLabAIVerification/poc-economic-setback) | 算力治理机制给规避者带来的成本，是否高于给正常用户带来的成本？ | 项目框架已搭好 |

### 原型与设计

| 仓库 | 研究问题 | 当前进展 |
|---|---|---|
| [hallmark](https://github.com/OpenLabAIVerification/hallmark) | 能否证明一项安全判定所用的激活值，正是模型实际使用的激活值？ | 已可运行：zkProbe 在 FlashProve 推理证明内部运行一个分类器。目前的证明基于合成样例。 |
| [open-co-audit](https://github.com/OpenLabAIVerification/open-co-audit) | 如果各方达成协议，调控前沿 AI 的发展节奏，他们如何对彼此算力设施中的工作负载进行分类？ | 一篇设计论文，也发布在 [LessWrong](https://www.lesswrong.com/posts/yvLqD5BrxhwZ473gQ/open-co-audit)，欢迎批评指正。暂无代码。 |

### 红队

| 仓库 | 研究问题 | 当前进展 |
|---|---|---|
| [redteam-pouw](https://github.com/OpenLabAIVerification/redteam-pouw) | 有用工作量证明和资源占满（exhaustion）方案究竟能保证什么？攻破它们的最低成本是多少？ | 首个评审进行中：Pearl cuPOW |
| [redteam](https://github.com/OpenLabAIVerification/redteam) | 在有人依赖某个验证设计之前，智能体能否先找出它的弱点？ | 项目框架已搭好 |

### 共享资源

- [knowledge-base](https://github.com/OpenLabAIVerification/knowledge-base)：共享知识库。记录每个实验的发现（包括失败的），以及论断、研究方向和开放问题的全景图。请从[索引](https://github.com/OpenLabAIVerification/knowledge-base/blob/main/index.md)开始。
- [lab](https://github.com/OpenLabAIVerification/lab)：把知识库和各个仓库汇成一张可以浏览的地图。首个版本见 [lab-xi-eight.vercel.app](https://lab-xi-eight.vercel.app/)。
- [autoresearch](https://github.com/OpenLabAIVerification/autoresearch)：智能体在固定预算内运行实验、起草发现，再由人来审阅。目前是项目框架，[正在征集挑战题目](https://github.com/OpenLabAIVerification/autoresearch/discussions/1)。
- [skills](https://github.com/OpenLabAIVerification/skills)：面向验证工作的智能体技能，以及精选的外部技能列表。

更多新项目请见[全部仓库](https://github.com/orgs/OpenLabAIVerification/repositories)。

## 我们如何工作

- 写代码之前，每个项目先说明自己的论断、所针对的攻击者，以及怎样才算成功。[发起项目](https://github.com/OpenLabAIVerification/knowledge-base/blob/main/workflows/start-a-project.md)
- 每项结果都作为一条“发现”写入知识库，附上对应的 commit 和命令，失败的结果也不例外。[提交发现](https://github.com/OpenLabAIVerification/knowledge-base/blob/main/workflows/report-a-finding.md)
- “发现”都是纯 Markdown 文件，人和编程智能体都能读写。大多数仓库带有 `AGENTS.md`。
- 方法公开。Inference Proofs 的规则写在 [STANDARD.md](https://github.com/OpenLabAIVerification/inference-proofs/blob/main/STANDARD.md) 中；如果改变测量内容，必须在同一个 pull request 里修改该文件。
- 默认许可证：代码采用 Apache-2.0；规范、数据、结果和笔记采用 CC BY 4.0。

## 治理

OLAV 是一个轻量的联合体，由 Lucid Computing 发起召集，该公司也赞助基准测试所需的算力。本组织独立于任何一个团队的产品。各团队如何共同决策，规则将由加入的团队一起制定。

## 加入我们

- **所有人**：到[讨论区](https://github.com/OpenLabAIVerification/knowledge-base/discussions)打个招呼，问什么都可以。没有哪个问题是“太基础”的。中文、英文都欢迎。
- **研究团队**：带着你的实验来。[提一个 issue](https://github.com/OpenLabAIVerification/knowledge-base/issues)，写明研究问题、思路和你的 GitHub 用户名，我们来创建仓库。
- **证明系统团队**：让你的系统出现在 Inference Proofs 上，请看[接入指南](https://github.com/OpenLabAIVerification/inference-proofs/blob/main/systems/README.md)。
- **密码学与安全研究者**：来攻击一个机制吧。论断卡片（claim card）、负向对照和各项目的攻击者说明，是最需要评审的地方。如果发现其他团队系统的漏洞，请先私下告知对方。
- **手上有 GPU 的工程师**：重跑一项结果。如果结果落在所声明的误差范围内，这条发现就会标记为“已复现”，并附上你的环境和用户名（[方法](https://github.com/OpenLabAIVerification/knowledge-base/blob/main/workflows/report-a-finding.md)）。
- **如果你关注某个验证技术所依赖的经验性论断**：[提出一个自动研究挑战](https://github.com/OpenLabAIVerification/autoresearch/discussions/1)。
- **政策与 AI 安全领域的读者**：告诉我们，在信赖这样一个证明之前，你需要先知道什么。可以从 [Learn 页面](https://www.inferenceproofs.ai/learn)（英文）开始。

期待与你一起，把这件事做成。
