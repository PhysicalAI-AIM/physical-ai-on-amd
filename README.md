# Physical AI on AMD

**一套在 AMD GPU 上动手做具身智能的 workshop，按开源生态的六个维度组织；本仓库是统一入口，放体系地图、学习路径、硬件路线与各 workshop 共用的约定，每个 workshop 的代码在各自仓库。**

六个维度里，上面四层（数据、训练与推理、评测、agentic）各对应一个 workshop；仿真器与底座两层不单独开课，写进每个 workshop 的环境章节，另由本仓库的移植说明承接。

## 体系：四层用法，两层底座

```text
┌──────────────────────────────────────────────────────────────────┐
│ Agentic Robotics   不改权重，改 harness / 技能 / 记忆，调用训好的策略  │
│                    System Two：LLM agent 规划与执行                 │
│                    System One：快速决策层，回答局部判断              │
└──────────────────────────────▲───────────────────────────────────┘
                               │ 调用训练出的策略
┌──────────────┐   ┌───────────┴──────┐   ┌──────────────────┐
│ Data Engine  │──▶│ Train & Inference│──▶│ Evaluation&Bench │
│ 产出：数据集  │   │ 产出：策略权重     │   │ 产出：评测结论     │
└──────▲───────┘   └──────────────────┘   └────────▲─────────┘
       │ 造场景、造物理                               │ 在仿真里打分
┌──────┴─────────────────────────────────────────────┴─────────┐
│ 仿真器    MuJoCo（含 Warp）、Genesis、SAPIEN、Isaac Lab 等          │
└──────────────────────────────▲───────────────────────────────┘
┌──────────────────────────────┴───────────────────────────────┐
│ 底座      渲染（EGL、光追）· 动力学 · 运动规划                       │
└──────────────────────────────────────────────────────────────┘
```

- **上面四层各开一个 workshop**：学员是使用者，每层都有能亲手做出的产物（一批数据、一个权重、一个评测分数、一个跑起来的 agent），四门课串起来就是上图的依赖链。
- **仿真器与底座不单独开课**：受众是做移植的开发者，学生在这两层做不出看得见的结果。每个 workshop 开头用一节讲「这门课在 AMD 上靠什么跑起来」；移植细节写进本仓库的 `docs/porting.md`（待写）。
- **世界模型不单列**：当 RL 环境用归训练，当评测裁判用归评测，分别在这两门课里出现。
- **每个项目只归一个维度**，用到别的维度时在地图上画箭头，不重复列。

## Workshop 地图

| 维度 | Workshop | 学员做出什么 | 状态 |
|---|---|---|---|
| 入门（跨数据、训练、评测） | [Robot_synthetic_data_generation_workshop](https://github.com/PhysicalAI-AIM/Robot_synthetic_data_generation_workshop) | Genesis 厨房场景里造 100 条 Franka 示范，微调 SmolVLA，回仿真闭环评测 | 已发布 |
| Data Engine | [interaction_sdg_workshop](https://github.com/PhysicalAI-AIM/interaction_sdg_workshop) | 用 Code-as-Policy 声明长程铰接任务（开抽屉、取放、关抽屉），规划无碰撞运动，导出 LeRobot 数据集 | 已发布（AAI Day 2026） |
| Train & Inference | 规划中 | 用 [RLinf](https://github.com/RLinf/RLinf) 对 VLA 做 RL 后训练；用 [vLLM-Omni](https://github.com/vllm-project/vllm-omni) 部署 VLA 或世界模型 | 规划中 |
| Evaluation & Bench | 规划中 | 用 [vla-evaluation-harness](https://github.com/allenai/vla-evaluation-harness) 在 [LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO) / [RoboTwin](https://github.com/RoboTwin-Platform/RoboTwin) 上评策略；世界模型当评测代理 | 规划中 |
| Agentic Robotics · System Two | `agentic_robotics_workshop` | 开源 LLM 当机器人策略：tool-call 与 code-as-policy 对比、谁来判定成功、经验写回技能 | 2026-12 制作中 |
| Agentic Robotics · System One | [RoboFastPath](https://github.com/ZJLi2013/RoboFastPath) | 决策模型只回答局部判断题，组合成动作，由仿真判定成败 | 已发布（研究原型） |

## 学习路径

1. **入门课**：先跑通「数据 → 训练 → 评测」一整条链。
2. **按兴趣深入一层**：数据（Real2Sim 交互数据）、训练与推理、评测、agentic，四门互不依赖。
3. **Agentic 两条线可连着上**：先 System Two 看 LLM 怎么驱动机器人，再 System One 看哪些判断能交给快速、带概率的决策模型。

## 硬件路线

延续入门课的两条路线：

| | CDNA3（MI300 / MI325） | RDNA4 / RDNA3.5（R9700 / W7900） |
|---|---|---|
| 入口 | [notebooks.amd.com](https://notebooks.amd.com) 上的 JupyterLab | 本地 docker |
| 渲染 | CPU 渲染（llvmpipe / OSMesa）；入门课实测评测成功率比 GPU 渲染低约 20 个点 | GPU 渲染（radeonsi） |
| 适合 | 训练、推理、低分辨率仿真评测、调用远端模型的 agent | 端到端造数据与高质量评测 |

## Agentic Robotics workshop（System Two）

开源模型能力有限，workshop 只选它们能做成的 benchmark，避免学员面对一片失败。

**模型接入**：[vLLM Semantic Router 的 System Duo](https://app.vllm-sr.ai/)，免费 key，OpenAI 兼容接口。`vllm-sr/auto` 按请求路由到 DeepSeek-V4.1-Flash、GLM-5.3-Flash、Qwen3.8-27B 之一；`/v1/systemone` 提供带概率的决策模型（d3、Vela 3.0）。限额以 [live 接口](https://app.vllm-sr.ai/pt/api/info) 为准；2026-12-02 读数为每个网络每小时 5 个、每天 20 个新 key，网络并发 36，课堂需要提前分批建 key。服务条款限研究与评估用途（[terms](https://app.vllm-sr.ai/terms)）。

**选 benchmark 的依据**（均为各工作自报）：

| 设置 | 开源模型读数 | 出处 |
|---|---|---|
| RoboDojo，uni-robot-agent harness | GLM-5.3-Flash 0%，Qwen3.8-27B 8.06% | [uni-robot-agent](https://github.com/Open-RUA/uni-robot-agent)（[arXiv 2611.01560](https://arxiv.org/abs/2611.01560)） |
| RoboDojo 39 任务，ORA code mode | DeepSeek-V4.1-Flash 48.7%，Qwen3.8-27B 15.4% | [ORA 博客](https://fastrua.ai/blog/2026-11-code-mode/) |
| RoboLab-120，Qwen3.8-27B | 不接 harness 5.4%，接入 ORA 52.5% | [ORA 博客](https://fastrua.ai/blog/2026-11-code-mode/) |
| LIBERO-Pro 80 例，ORA | DeepSeek-V4.1-Flash 65/80 | [ORA Model APIs 文档](https://fastrua.ai/ora/docs/getting-started/model-apis/) |
| RoboTwin 2.0，RoboScript | DeepSeek-V4.1-Flash 78.1% | [RoboScript](https://github.com/ArcheOne-AI/RoboScript)（[arXiv 2611.12885](https://arxiv.org/abs/2611.12885)） |

结论：用 LIBERO 一类任务，不用 RoboDojo；路由一旦落到较弱的模型，RoboDojo 上基本全失败。

**模块草案**：

| 模块 | 内容 | 依据 |
|---|---|---|
| AR01 Agent 当策略 | 接入 `vllm-sr/auto`，tool-call agent 在 LIBERO 上完成简单任务 | [Harness VLA / RPent](https://arxiv.org/abs/2607.08448)、[ORA](https://github.com/fast-rua/ORA) |
| AR02 Harness 决定成绩 | 同一任务换成写代码组合原语，比成功率与 token | [PyRUA-Lean](https://github.com/DAGroup-PKU/PyRUA-Lean)、[ASPIRE](https://research.nvidia.com/labs/gear/aspire/)、[AMP1](https://github.com/apple-aiml-research/ml-amp) |
| AR03 谁来判定成功 | 用 System One 判断末帧是否完成，与环境原生判定对比，算误报率 | [RUIBench](https://arxiv.org/abs/2611.31115)：失败回合中 82.1% 仍被 agent 声明完成 |
| AR04 经验写回 | 从记忆到技能代码 | [RoboRSI](https://github.com/nssmd/RoboRSI)、[ASPIRE](https://research.nvidia.com/labs/gear/aspire/) |
| AR05 训练小规划器（进阶） | 在 harness 里对小规划器做一步 RL | [AgenticRoboRL](https://github.com/xinxinliu-ai/AgenticRoboRL) |

待核实：notebooks.amd.com 能否使用自定义镜像；LIBERO 在 CDNA3 JupyterLab 里无显示渲染的可行性；各模块在 `vllm-sr/auto` 路由下的实际成功率（需讲师预跑后才能定任务清单）。

## RoboFastPath（System One）

决策模型只回答局部是 / 否题，意图表组合成动作，确定性几何控制执行，成功由仿真判定。[RoboJEV](https://github.com/lykycy123/RoboJEV) pick-and-place、种子 2000–2009 上：模型直接八选一动作 0/10，[Decision-1.0-Nox-4B](https://huggingface.co/llm-semantic-router/Decision-1.0-Nox-4B) 回答七个局部谓词 9/10，代码精确谓词 10/10。谓词都能从仿真特权状态精确算出，这个结果说明接口拆分可行，不说明模型强于规则。只需 MuJoCo + OSMesa，CDNA3 notebook 可跑。

待核实：vllm-sr `/v1/systemone` 的问题格式与 RoboFastPath 客户端（`Choice`、`Noul`）是否直接兼容；不兼容时在 `providers/` 加一个 vllm-sr provider。

## 每个 workshop 的共用约定

- **只放胶水**：notebook、Dockerfile、构建脚本；重依赖构建时从官方上游拉取，不 vendoring。
- **依赖来源表**：每个依赖写来源、许可证、由哪个镜像烘入；非开放许可证（如 NVIDIA research-only 的权重）单独标出边界。
- **按硬件分路线**：CDNA3 与 RDNA 各一条，写清时长与差异。
- **双语**：README 与 notebook 提供中英文。
- **失败也留证据**：公开失败样例与区间，不只展示成功回合。
- **AI 使用披露**：写明工具与参与程度。

## 参考与引用

### 课程形式参考

只参考形式，未使用其课程内容、代码、notebook 或资产：

- [AMDResearch/aup-teaching-labs](https://github.com/AMDResearch/aup-teaching-labs)：参考了按「方向 / track / course」分目录、编号 notebook（如 `GS01_`…）、每门课一个 Dockerfile、README 用学习路径表配演示动图的组织方式。其 Physical AI 课程覆盖仿真入门（Genesis、MuJoCo、MJX）与真机部署（SO-101、ROS2），本体系不重复这些主题。
- [AMDResearch/aup-learning-cloud](https://github.com/AMDResearch/aup-learning-cloud)：参考其预装 ROCm JupyterHub 的交付方式。
- [AMD AI Academy](https://academy.amd.com/) 与 [notebooks.amd.com](https://notebooks.amd.com)：参考「模块 = 讲义 + 浏览器内 GPU notebook lab」的自学课程形式与 lab 启动方式（[ROCm Certified 页面](https://developer.amd.com/rocm-certified/)）。

### 体系与选题来源

- 六维度划分：作者对具身智能开源生态的梳理。
- Agentic Robotics 选题：[exocortex](https://zjli2013.github.io/exocortex-site/) 的 agentic-robotics 方向收录；表中数字取自各工作原文，均为自报。

### 上游项目

| 项目 | 用途 |
|---|---|
| [Genesis](https://github.com/Genesis-Embodied-AI/genesis-world)、[MuJoCo](https://github.com/google-deepmind/mujoco) | 仿真器 |
| [LeRobot](https://github.com/huggingface/lerobot) | 数据格式与策略接口 |
| [LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO)、[RoboTwin](https://github.com/RoboTwin-Platform/RoboTwin) | 评测 benchmark |
| [vla-evaluation-harness](https://github.com/allenai/vla-evaluation-harness) | 评测框架（组织内有 [fork](https://github.com/PhysicalAI-AIM/vla-evaluation-harness)） |
| [RLinf](https://github.com/RLinf/RLinf)、[vLLM-Omni](https://github.com/vllm-project/vllm-omni) | 训练与推理 |
| [vLLM Semantic Router · System Duo](https://app.vllm-sr.ai/) | Agentic workshop 的模型接口 |
| [RoboJEV](https://github.com/lykycy123/RoboJEV)、[Decision-1.0-Nox-4B](https://huggingface.co/llm-semantic-router/Decision-1.0-Nox-4B)、[LLM2Jev](https://github.com/tic-top/llm2jev) | RoboFastPath 的任务、决策模型与读出 |

### Agentic Robotics 相关工作

| 工作 | 链接 |
|---|---|
| Harness VLA（RPent） | [arXiv 2607.08448](https://arxiv.org/abs/2607.08448) |
| ORA | [GitHub](https://github.com/fast-rua/ORA)、[博客](https://fastrua.ai/blog/2026-11-code-mode/) |
| RoboScript | [GitHub](https://github.com/ArcheOne-AI/RoboScript)、[arXiv 2611.12885](https://arxiv.org/abs/2611.12885) |
| uni-robot-agent | [GitHub](https://github.com/Open-RUA/uni-robot-agent)、[arXiv 2611.01560](https://arxiv.org/abs/2611.01560) |
| RUIBench | [arXiv 2611.31115](https://arxiv.org/abs/2611.31115) |
| PyRUA-Lean | [GitHub](https://github.com/DAGroup-PKU/PyRUA-Lean) |
| ASPIRE | [项目页](https://research.nvidia.com/labs/gear/aspire/) |
| AMP1 | [GitHub](https://github.com/apple-aiml-research/ml-amp)、[arXiv 2611.09892](https://arxiv.org/abs/2611.09892) |
| RoboRSI | [GitHub](https://github.com/nssmd/RoboRSI) |
| AgenticRoboRL | [GitHub](https://github.com/xinxinliu-ai/AgenticRoboRL) |

## AI 使用披露

本 README 由 Cursor agent 在维护者指导下起草：agent 检索并汇总了上述公开仓库、文档与论文中的信息并写成初稿；体系划分、选题与是否发布由维护者决定，维护者审阅后对内容负责。
