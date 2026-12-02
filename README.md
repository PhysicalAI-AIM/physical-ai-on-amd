# Physical AI on AMD

**一套面向入门者、在 AMD GPU 上动手体验具身智能的 workshop：一门 60 分钟的旗舰课把整个生态走一遍，再配若干门 40–60 分钟、各围绕一个体验的深入课。** 本仓库是统一入口，放课程地图、设计原则、硬件路线与共用约定；每门课的代码在各自仓库。

## 设计原则

一节 workshop 只有 40–60 分钟，参与者多为入门者，所以课按「参与者现场看到、做到什么」来设计，不按技术栈分层：

- **每门课一个「哇」时刻，前 10 分钟内出现**：机器人听懂一句话动起来、在世界模型里驾驶、同一个策略改进前后的对比。
- **现场计算不超过 10 分钟**，其余预先算好；每一步备三档兜底：现场运行 → 加载缓存结果 → 播放录制视频。
- **训练以「烹饪节目」呈现**：现场只跑一步或几分钟，看清各组件如何连起来，然后加载预先训好的 checkpoint，由参与者自己跑评测，对比训练前后。
- **每门课以评测收尾**：跑若干种子，屏幕上给出成功率与失败视频；成功只由环境判定。
- **每门课留 5 分钟「幕后」**：讲这门课在 AMD 上靠什么跑起来（仿真器、渲染、ROCm 栈）。

## 生态地图（背景）

课程覆盖的生态分六个维度：四层用法串成一条依赖链，两层底座垫在下面。旗舰课按这条链走一遍，深入课各取一段。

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

世界模型不单列：当 RL 环境用归训练，当评测代理用归评测。

## 旗舰课：60 分钟看懂 Physical AI

一个 notebook，全程同一个场景与任务（厨房里抓取方块），沿依赖链走一遍：

| 时间 | 环节 | 参与者看到 / 做到 | 现场计算 |
|---|---|---|---|
| 0–5 | 地图 | 六个维度怎么连成一条链 | 无 |
| 5–15 | 数据 | 现场生成 5 条示范并回放，再加载预生成的 100 条 | 约 3 分钟 |
| 15–25 | 策略 | 加载微调好的 SmolVLA 在仿真里执行；改一句指令，看它如何失败 | 推理 |
| 25–35 | 训练前后 | 基座与微调后的 checkpoint 各跑 10 个种子，对比成功率 | 推理 |
| 35–50 | Agent | 用自然语言给机器人下指令（开源 LLM），再让决策模型判断任务是否真的完成，与环境判定对比 | API 调用 |
| 50–60 | 世界模型 | 输入动作，看世界模型生成接下来的画面 | 推理 |

数据与策略两段沿用入门课 [Robot_synthetic_data_generation_workshop](https://github.com/PhysicalAI-AIM/Robot_synthetic_data_generation_workshop) 的场景、数据集与 SmolVLA checkpoint。

## 深入课

| 课 | 「哇」时刻 | 入门适配 | 仓库 / 状态 |
|---|---|---|---|
| 跟机器人对话（Agent · System Two） | 一句话让机器人在仿真里完成任务；任务变难后失败，参与者改 harness 修好 | 最适合，系列门面 | `agentic_robotics_workshop`，2026-12 制作中 |
| 机器人的快脑（Agent · System One） | 每步决策毫秒级返回，并给出每个判断的置信度；对比「让模型直接选动作」全部失败 | 适合，episode 短，CPU 可跑 | [RoboFastPath](https://github.com/ZJLi2013/RoboFastPath)，已发布（研究原型） |
| 合成数据工厂 | 一键生成一批示范，数据变成策略，再闭环评测 | 适合；现场计算需从 20–30 分钟压缩 | [Robot_synthetic_data_generation_workshop](https://github.com/PhysicalAI-AIM/Robot_synthetic_data_generation_workshop)，已发布 |
| Real2Sim 交互数据 | 开抽屉 → 取放 → 关抽屉的长程任务，由代码声明自动生成数据 | 偏进阶 | [interaction_sdg_workshop](https://github.com/PhysicalAI-AIM/interaction_sdg_workshop)，已发布（AAI Day 2026） |
| 在世界模型里玩 | 参与者给动作，世界模型实时生成画面；与仿真真值并排对比，看它哪里「想象」错了 | 很适合，视觉冲击最强 | 规划中；用 [vLLM-Omni](https://github.com/vllm-project/vllm-omni) 部署世界模型 |
| 让策略变好（选修） | 现场跑一轮 RL，看 rollout、奖励、更新怎么连起来；加载训好的模型对比前后 | 进阶；只看前后对比时入门可跟 | 规划中；用 [RLinf](https://github.com/RLinf/RLinf) |

### 跟机器人对话（System Two）

**模型接入**：[vLLM Semantic Router 的 System Duo](https://app.vllm-sr.ai/)，免费 key，OpenAI 兼容接口。`vllm-sr/auto` 按请求路由到 DeepSeek-V4.1-Flash、GLM-5.3-Flash、Qwen3.8-27B 之一；`/v1/systemone` 提供带概率的决策模型（d3、Vela 3.0）。限额以 [live 接口](https://app.vllm-sr.ai/pt/api/info) 为准，2026-12-02 读数为每个网络每小时 5 个、每天 20 个新 key，网络并发 36，现场课需提前发放 key；服务条款限研究与评估用途（[terms](https://app.vllm-sr.ai/terms)）。

**选任务**：开源模型在难 benchmark 上几乎全失败，课程只用它们能做成的任务（数字均为各工作自报）：

| 设置 | 开源模型读数 | 出处 |
|---|---|---|
| RoboDojo，uni-robot-agent harness | GLM-5.3-Flash 0%，Qwen3.8-27B 8.06% | [uni-robot-agent](https://github.com/Open-RUA/uni-robot-agent)（[arXiv 2611.01560](https://arxiv.org/abs/2611.01560)） |
| RoboDojo 39 任务，ORA code mode | DeepSeek-V4.1-Flash 48.7%，Qwen3.8-27B 15.4% | [ORA 博客](https://fastrua.ai/blog/2026-11-code-mode/) |
| RoboLab-120，Qwen3.8-27B | 不接 harness 5.4%，接入 ORA 52.5% | [ORA 博客](https://fastrua.ai/blog/2026-11-code-mode/) |
| LIBERO-Pro 80 例，ORA | DeepSeek-V4.1-Flash 65/80 | [ORA Model APIs 文档](https://fastrua.ai/ora/docs/getting-started/model-apis/) |
| RoboTwin 2.0，RoboScript | DeepSeek-V4.1-Flash 78.1% | [RoboScript](https://github.com/ArcheOne-AI/RoboScript)（[arXiv 2611.12885](https://arxiv.org/abs/2611.12885)） |

据此用 LIBERO 一类短任务，不用 RoboDojo；agent episode 设步数上限（ORA 报告中位 episode 14–25 分钟，课上放不下）。

**流程（约 50 分钟）**：

| 分钟 | 环节 | 依据 |
|---|---|---|
| 0–10 | 接入 `vllm-sr/auto`，一句指令让 tool-call agent 完成简单任务 | [Harness VLA / RPent](https://arxiv.org/abs/2607.08448)、[ORA](https://github.com/fast-rua/ORA) |
| 10–25 | 同一任务改成写代码组合原语，比成功率与 token | [PyRUA-Lean](https://github.com/DAGroup-PKU/PyRUA-Lean)、[ASPIRE](https://research.nvidia.com/labs/gear/aspire/)、[AMP1](https://github.com/apple-aiml-research/ml-amp) |
| 25–40 | 谁来判定成功：决策模型看末帧判断是否完成，与环境判定对比，算误报率 | [RUIBench](https://arxiv.org/abs/2611.31115)：失败回合中 82.1% 仍被 agent 声明完成 |
| 40–50 | 难任务失败后，把一次成功写回技能，再跑一次 | [RoboRSI](https://github.com/nssmd/RoboRSI)、[ASPIRE](https://research.nvidia.com/labs/gear/aspire/) |

### 机器人的快脑（System One）

决策模型只回答局部是 / 否题，意图表组合成动作，确定性几何控制执行，成功由仿真判定。[RoboJEV](https://github.com/lykycy123/RoboJEV) pick-and-place、种子 2000–2009 上：模型直接八选一动作 0/10，[Decision-1.0-Nox-4B](https://huggingface.co/llm-semantic-router/Decision-1.0-Nox-4B) 回答七个局部谓词 9/10，代码精确谓词 10/10。谓词都能从仿真特权状态精确算出，这说明接口拆分可行，不说明模型强于规则——这一点本身就是课上要讲的。只需 MuJoCo + OSMesa，CDNA3 notebook 可跑。

### 在世界模型里玩

参与者输入动作，看动作条件世界模型生成接下来的画面，再与仿真真值并排比较。候选模型取自组织内已移植的 fork：[Matrix-Game](https://github.com/SkyworkAI/Matrix-Game)（[fork](https://github.com/PhysicalAI-AIM/Matrix-Game)）、[RealWonder](https://github.com/liuwei283/RealWonder)（[fork](https://github.com/PhysicalAI-AIM/RealWonder)）、[HyDRA](https://github.com/H-EmbodVis/HyDRA)（[fork](https://github.com/PhysicalAI-AIM/HyDRA)），经 [vLLM-Omni](https://github.com/vllm-project/vllm-omni) 部署。

## 硬件路线

| | CDNA3（MI300 / MI325） | RDNA4 / RDNA3.5（R9700 / W7900） |
|---|---|---|
| 入口 | [notebooks.amd.com](https://notebooks.amd.com) 上的 JupyterLab | 本地 docker |
| 渲染 | CPU 渲染（llvmpipe / OSMesa）；入门课实测评测成功率比 GPU 渲染低约 20 个点 | GPU 渲染（radeonsi） |
| 适合 | 推理、调用远端模型的 agent、低分辨率仿真评测、世界模型部署 | 端到端造数据与高质量评测 |

## 待核实

- notebooks.amd.com 能否使用自定义镜像，单次 lab 时长上限。
- LIBERO 在 CDNA3 JupyterLab 中无显示渲染的可行性。
- 各 agent 环节在 `vllm-sr/auto` 路由下的实际成功率；讲师预跑后才能定任务清单。
- vllm-sr `/v1/systemone` 的问题格式与 RoboFastPath 客户端（`Choice`、`Noul`）是否直接兼容；不兼容时在 `providers/` 加一个 vllm-sr provider。
- 世界模型在 notebook 环境里能否流式出帧，帧率是否够交互。

## 每门课的共用约定

- **只放胶水**：notebook、Dockerfile、构建脚本；重依赖构建时从官方上游拉取，不 vendoring。
- **依赖来源表**：每个依赖写来源、许可证、由哪个镜像烘入；非开放许可证（如 NVIDIA research-only 的权重）单独标出边界。
- **三档兜底**：现场运行、缓存结果、录制视频，任何一步断了都能接着讲。
- **按硬件分路线**：CDNA3 与 RDNA 各一条，写清时长与差异。
- **双语**：README 与 notebook 提供中英文。
- **失败也留证据**：公开失败样例与区间，不只展示成功回合。
- **AI 使用披露**：写明工具与参与程度。

## 参考与引用

### 课程形式参考

只参考形式，未使用其课程内容、代码、notebook 或资产：

- [AMDResearch/aup-teaching-labs](https://github.com/AMDResearch/aup-teaching-labs)：参考了按「方向 / track / course」分目录、编号 notebook（如 `GS01_`…）、每门课一个 Dockerfile、README 用学习路径表配演示动图的组织方式。其 Physical AI 课程覆盖仿真入门（Genesis、MuJoCo、MJX）与真机部署（SO-101、ROS2），本系列不重复这些主题。
- [AMDResearch/aup-learning-cloud](https://github.com/AMDResearch/aup-learning-cloud)：参考其预装 ROCm JupyterHub 的交付方式。
- [AMD AI Academy](https://academy.amd.com/) 与 [notebooks.amd.com](https://notebooks.amd.com)：参考「模块 = 讲义 + 浏览器内 GPU notebook lab」的自学课程形式与 lab 启动方式（[ROCm Certified 页面](https://developer.amd.com/rocm-certified/)）。

### 体系与选题来源

- 六维度生态地图：作者对具身智能开源生态的梳理。
- Agentic Robotics 选题：[exocortex](https://zjli2013.github.io/exocortex-site/) 的 agentic-robotics 方向收录；表中数字取自各工作原文，均为自报。

### 上游项目

| 项目 | 用途 |
|---|---|
| [Genesis](https://github.com/Genesis-Embodied-AI/genesis-world)、[MuJoCo](https://github.com/google-deepmind/mujoco) | 仿真器 |
| [LeRobot](https://github.com/huggingface/lerobot) | 数据格式与策略接口 |
| [LIBERO](https://github.com/Lifelong-Robot-Learning/LIBERO)、[RoboTwin](https://github.com/RoboTwin-Platform/RoboTwin) | 评测 benchmark |
| [vla-evaluation-harness](https://github.com/allenai/vla-evaluation-harness) | 评测框架（组织内 [fork](https://github.com/PhysicalAI-AIM/vla-evaluation-harness)） |
| [RLinf](https://github.com/RLinf/RLinf) | RL 训练（选修课） |
| [vLLM-Omni](https://github.com/vllm-project/vllm-omni) | 世界模型与多模态部署 |
| [Matrix-Game](https://github.com/SkyworkAI/Matrix-Game)、[RealWonder](https://github.com/liuwei283/RealWonder)、[HyDRA](https://github.com/H-EmbodVis/HyDRA) | 世界模型候选 |
| [vLLM Semantic Router · System Duo](https://app.vllm-sr.ai/) | Agent 课的模型接口 |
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

## AI 使用披露

本 README 由 Cursor agent 在维护者指导下起草：agent 检索并汇总了上述公开仓库、文档与论文中的信息并写成初稿；课程结构、选题与是否发布由维护者决定，维护者审阅后对内容负责。
