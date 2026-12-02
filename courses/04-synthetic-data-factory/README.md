# 合成数据工厂：造数据 → 微调 SmolVLA → 闭环评测

| 俯视相机 | 腕部相机 |
|---|---|
| ![Genesis 厨房场景俯视相机，Franka 抓取红色方块](https://raw.githubusercontent.com/PhysicalAI-AIM/Robot_synthetic_data_generation_workshop/main/images/kitchen_wrist/ep0_f067_up.png) | ![同一帧的腕部相机画面](https://raw.githubusercontent.com/PhysicalAI-AIM/Robot_synthetic_data_generation_workshop/main/images/kitchen_wrist/ep0_f067_wrist.png) |

**在 Genesis 厨房场景里让 Franka 生成抓取示范，用这批数据微调 SmolVLA，再回到仿真闭环评测成功率与视频。**

课程代码在 [PhysicalAI-AIM/Robot_synthetic_data_generation_workshop](https://github.com/PhysicalAI-AIM/Robot_synthetic_data_generation_workshop)，本目录只做入口。

| 时长 | 难度 | 硬件路线 | 需要 API key |
|---|---|---|---|
| CDNA3 约 20 分钟计算；RDNA 约 35–39 分钟计算 | 入门 | CDNA3 notebook（用预生成数据集）/ RDNA4、RDNA3.5 本地 docker（端到端） | 否 |

## 依赖

| 项 | 要求 |
|---|---|
| 硬件 | CDNA3（MI300 / MI325，ROCm 6.x）或 RDNA4（R9700，ROCm 7.2）/ RDNA3.5（W7900）；显存 ≥4 GB |
| 镜像 | `docker/build.sh` 构建 `workshop-genesis`（约 40 分钟，含 Taichi kernel 缓存与模型） |
| 下载 | 厨房场景资产约 130 MB；[预生成数据集](https://huggingface.co/datasets/lidavidsh/franka-pick-kitchen-up-wrist-100ep-genesis)约 200 MB；SmolVLA base 450M |
| 网络 | Hugging Face 或 ModelScope；镜像已缓存模型时可离线 |

### API

不需要。

## 限制

- **CDNA3 没有图形管线**，评测走 CPU 渲染（llvmpipe）：同一 checkpoint，CPU 渲染评测 25%，GPU 渲染 45%；需要可比较的成功率时在 RDNA 节点评测（[上游 Appendix A](https://github.com/PhysicalAI-AIM/Robot_synthetic_data_generation_workshop#appendix-a-rendering-backend--cdna3-vs-rdna4)）。
- CDNA3 首次 Genesis CPU 编译 20–30 分钟；预构建镜像已含缓存。
- CDNA3 路线跳过现场造数据，只演示 2–3 条示范；端到端造 100 条示范只在 RDNA 上跑（约 23 分钟）。
- 评测成功率随种子波动大（单种子 35–60%），报告时汇总 ≥3 个评测种子。
- 40–60 分钟课时下，RDNA 端到端路线计算时间偏长，课程版需要压缩。

## 第三方依赖

| 依赖 | 来源 | 许可证 |
|---|---|---|
| Genesis | [Genesis-Embodied-AI/genesis-world](https://github.com/Genesis-Embodied-AI/genesis-world) | Apache-2.0 |
| LeRobot（含 SmolVLA） | [huggingface/lerobot](https://github.com/huggingface/lerobot) | Apache-2.0 |
| 厨房场景 | 上游 README 的 `scripts/00_download_kitchen.py` | 见上游 |

## 参考

- [Robot_synthetic_data_generation_workshop](https://github.com/PhysicalAI-AIM/Robot_synthetic_data_generation_workshop)：课程代码、notebook、参考时长与结果
- [SmolVLA](https://huggingface.co/blog/smolvla)：被微调的 VLA
- [World Labs Marble](https://marble.worldlabs.ai/)：自定义场景生成
