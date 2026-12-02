# 机器人的快脑：System One 决策层

[![决策模型回答局部判断题，Franka 在 RoboJEV 中完成 pick-and-place（seed 2001）](https://raw.githubusercontent.com/ZJLi2013/RoboFastPath/main/docs/videos/nox-mixed-success-seed-2001.jpg)](https://github.com/ZJLi2013/RoboFastPath/blob/main/docs/videos/nox-mixed-success-seed-2001.mp4)

**决策模型只回答「夹爪对准了吗」这类局部是 / 否题，意图表把答案组合成动作，几何控制执行，成功由仿真判定；参与者对比「模型直接选动作」全部失败与「模型回答局部判断」9/10 成功。**

课程代码在 [ZJLi2013/RoboFastPath](https://github.com/ZJLi2013/RoboFastPath)，本目录只做入口。

| 时长 | 难度 | 硬件路线 | 需要 API key |
|---|---|---|---|
| 40 分钟（课程版待整理） | 入门 | 仿真：CPU（MuJoCo + OSMesa）；决策模型：MI300X 自部署，或 vLLM-SR Duo（兼容性待核实） | 用 Duo 时需要 |

```mermaid
flowchart LR
  S[RoboJEV 状态快照] --> P1[System One 决策模型<br/>局部谓词 + 置信度]
  S --> P2[代码<br/>精确谓词]
  P1 --> I[同一张意图表]
  P2 --> I
  I --> A[确定性几何动作]
  A --> E[RoboJEV 控制器与评测器<br/>判定成败]
```

## 依赖

| 项 | 要求 |
|---|---|
| 系统 | Linux，Python 3.11 / 3.12，`libosmesa6` |
| 仿真 | MuJoCo，CPU 渲染（OSMesa）；`scripts/run_robojev.sh setup` 拉取固定版本 RoboJEV 与 Franka 资产 |
| 决策模型（自部署） | [Decision-1.0-Nox-4B](https://huggingface.co/llm-semantic-router/Decision-1.0-Nox-4B) 固定 revision，单张 MI300X（`gfx942`），用模型包自带的 `Dockerfile.runtime`；模型包会拒绝 MI350X（`gfx950`） |
| 网络 | GitHub、Hugging Face |

### API

自部署 Nox 时不需要外部 API。课堂上不给每人配 GPU 时，改用 [vLLM Semantic Router · System Duo](https://app.vllm-sr.ai/) 的 `/v1/systemone`（d3、Vela 3.0 决策模型）：

- RoboFastPath 客户端发送 `type: "noul"` 的问题，读取 `answers.<id>.noul`（[provider 契约](https://github.com/ZJLi2013/RoboFastPath/blob/main/docs/reproduction.md#5-add-another-decision-provider)）；Duo 是否接受同一格式**待核实**，不兼容时在 `providers/` 下加一个 Duo provider
- key、限额与条款见 [课程模板的 API 一节](../../docs/course-template.md#api)

## 限制

- 只覆盖一个 RoboJEV 任务与一个决策模型；换用 Duo 的决策模型后成功率需重新测量，不能沿用 9/10。
- 模型读取的是仿真特权结构化状态，不是相机画面。
- 代码精确谓词 10/10，更强也更便宜；9/10 区间很宽，说明接口拆分可行，不说明模型强于规则。
- 未测真机。

## 参考

- [RoboFastPath](https://github.com/ZJLi2013/RoboFastPath)：实验代码、视频与[复现文档](https://github.com/ZJLi2013/RoboFastPath/blob/main/docs/reproduction.md)
- [RoboJEV](https://github.com/lykycy123/RoboJEV)：pick-and-place 任务与评测器
- [Decision-1.0-Nox-4B](https://huggingface.co/llm-semantic-router/Decision-1.0-Nox-4B)：决策模型
- [LLM2Jev](https://github.com/tic-top/llm2jev)：让 chat 模型输出 Jev 兼容读数
