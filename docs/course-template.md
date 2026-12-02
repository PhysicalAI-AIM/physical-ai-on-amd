# <课程名>

![<一句话描述图里是什么>](assets/hero.gif)

**<一句话：参与者在这门课里看到、做出什么。>**

| 时长 | 难度 | 硬件路线 | 需要 API key |
|---|---|---|---|
| <40–60> 分钟 | 入门 / 进阶 | CDNA3 notebook / RDNA 本地 docker / CPU | 否 / 是（vLLM-SR Duo） |

## 你会做什么

| 分钟 | 环节 | 你看到 / 做到 | 现场计算 |
|---|---|---|---|
| 0–10 | | | |

## 依赖

| 项 | 要求 |
|---|---|
| 硬件 | <GPU 型号或 CPU；显存；是否需要图形管线> |
| 镜像 | <镜像名与构建方式> |
| 下载 | <模型、数据、资产的大小与来源> |
| 网络 | <需要访问的域名> |

### API

<不需要时写「不需要」。需要时：>

本课调用 [vLLM Semantic Router · System Duo](https://app.vllm-sr.ai/)：

- 接口：`vllm-sr/auto`（Chat Completions）/ `/v1/systemone`（决策模型）
- key：免费，首次运行生成，存 `~/.config/vllm-sr/key` 或环境变量 `VLLM_SR_API_KEY`；不要写进 notebook
- 限额：以 [live 接口](https://app.vllm-sr.ai/pt/api/info) 为准；现场课提前发放 key（每个网络每小时可建 key 数有限）
- 条款：研究与评估用途（[terms](https://app.vllm-sr.ai/terms)），请求会被记录（[logging](https://app.vllm-sr.ai/docs#logging)）

## 限制

- <在哪条路线上什么不行，实测数字与出处>

## 运行

```bash
<最短启动命令>
```

## 兜底

| 环节 | 现场失败时 |
|---|---|
| | 加载 `<缓存路径>` / 播放 `<视频>` |

## 第三方依赖

| 依赖 | 来源 | 许可证 | 由谁烘入 |
|---|---|---|---|
| | | | |

## 参考

- <工作或项目>：<链接>，用于 <哪一步>
