# Real2Sim 交互数据：用代码声明长程铰接任务

```mermaid
flowchart LR
  R[Real2Sim 资产<br/>带关节的抽屉] --> C[Code-as-Policy 声明任务<br/>open → pick → place → close]
  C --> G[GraspGen<br/>学习式抓取]
  C --> M[rocRobo<br/>无碰撞运动规划]
  G --> E[Genesis 中执行一条 episode]
  M --> E
  E --> D[LeRobot 数据集]
```

**用几行 Code-as-Policy 声明「开抽屉 → 取物 → 放入 → 关抽屉」，由学习式抓取与无碰撞运动规划生成一条可交互的长程示范，导出 LeRobot 数据集；改一行声明就换一个任务。**

课程代码在 [PhysicalAI-AIM/interaction_sdg_workshop](https://github.com/PhysicalAI-AIM/interaction_sdg_workshop)（AAI Day 2026），本目录只做入口。范围只到数据生成，不含训练与评测。

| 时长 | 难度 | 硬件路线 | 需要 API key |
|---|---|---|---|
| 一次现场课（时长见上游 notebook） | 进阶 | 仅 CDNA3（MI300 / MI325，`gfx942`） | 否 |

## 依赖

| 项 | 要求 |
|---|---|
| 硬件 | CDNA3（MI300 / MI325，`gfx942`）；不支持 RDNA |
| 镜像 | 两容器部署（`scripts/build.sh`：base、workshop、rocRobo sidecar，需挂载 `docker.sock`）或单镜像部署（`scripts/build-allinone.sh`，不需要 `docker.sock`） |
| 基础栈 | ROCm 6.4.3 + Genesis 0.4.5（固定版本；Genesis 1.0 在 `gfx942` 上段错误）；rocRobo 用单独的 ROCm 7.2 JAX 前缀 |
| 网络 | 构建时从 GitHub 与 Hugging Face 拉取上游 |

### API

不需要。

## 限制

- **GraspGen 及其权重是 NVIDIA research / evaluation 许可**，非商用；每个 `pick` 都依赖它，没有解析式回退。构建镜像即视为接受该许可，仓库不再分发它们。
- 只覆盖数据生成；要训练与评测，接 [合成数据工厂](../04-synthetic-data-factory/README.md) 的流程。
- 两容器部署要求容器能访问 docker daemon；托管 notebook 平台用单镜像部署。
- 本目录缺一张实际运行截图或动图（见 [待补素材](../../README.md#待补素材)）。

## 第三方依赖

| 依赖 | 来源 | 许可证 |
|---|---|---|
| RoboSmith | [ZJLi2013/RoboSmith](https://github.com/ZJLi2013/RoboSmith) | Apache-2.0 |
| rocRobo | [ZJLi2013/rocRobo](https://github.com/ZJLi2013/rocRobo) | 仓库未声明许可证 |
| spconv_rocm | [ZJLi2013/spconv_rocm](https://github.com/ZJLi2013/spconv_rocm) | Apache-2.0 |
| GraspGen 与权重 | [NVlabs/GraspGen](https://github.com/NVlabs/GraspGen)、[GraspGenModels](https://huggingface.co/adithyamurali/GraspGenModels) | **NVIDIA research / eval only** |
| Genesis 0.4.5、LeRobot 0.4.4 | PyPI / GitHub | Apache-2.0 |

## 参考

- [interaction_sdg_workshop](https://github.com/PhysicalAI-AIM/interaction_sdg_workshop)：课程代码、notebook 与部署说明
