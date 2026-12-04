# Game Boy 3D · Qwen 本地生成

同一「Game Boy 3D」任务由本机部署的 Qwen 模型生成的另一份结果。深色 HUD 中文界面：机身色板切换、自动旋转开关、屏幕开关、视角复位，LCD 上跑四色绿屏的骨牌雨动画；双击画面复位视角。`three.min.js`（r128）随目录打包，无 CDN 依赖，**直接双击 `file://` 打开即可离线运行**。

页面底部的「本地模型」按钮可展开一张部署参数卡，记录本次生成所用的模型与运行参数。

## 文件

| 文件 | 说明 |
|---|---|
| `index.html` | 页面本体。HTML、CSS 和脚本都在这一个文件里。 |
| `three.min.js` | three.js r128 本地打包，无网络依赖。 |
| `README.md` | 本说明。 |

## 部署信息（2026-12-04 会话日志记录）

本页面的全部 HTML / CSS / WebGL 脚本由本机部署的 **unsloth/Qwen3.8-27B-GGUF** 以 agentic 编码会话开发：模型经 Unsloth Studio 的 OpenAI 兼容接口接入 ZCode，自主读写文件、执行命令完成整页代码。

**任务运行时长：54m48s**（会话于 03:04 llama-server 就绪后开始，约 03:59 结束；服务器空转至 15:00 被结束。以下参数取自该次会话的 llama-server 详细日志）。

| 项目 | 值 |
|---|---|
| 编排服务 | `unsloth studio --api-only -H 127.0.0.1 -p 8888` |
| 推理后端 | Unsloth 构建的 llama.cpp `llama-server`（build 12858） |
| 模型 | `unsloth/Qwen3.8-27B-GGUF`，27.32 B 参数，原生 256K 上下文，带 1 层 MTP（nextn）与视觉编码器 |
| 权重量化 | UD-IQ3_XXS（Unsloth Dynamic，≈3.20 bpw），权重 10.18 GiB；mmproj-F16 0.84 GiB 留在 CPU（`--no-mmproj-offload`，显存放不下） |
| KV 缓存 | q4_0（K、V均是），flash-attn 开；MTP 草稿层 KV 为 f16（512 MiB） |
| 上下文 | `-c 131072`（256K 原生，按显存 fit），并发 slots 4 → 1 |
| 推测解码 | `--spec-type draft-mtp`（模型内置 MTP 草稿，n≤2）；全程接受率 79.3%，平均每次接受 2.42 tok |
| GPU | RTX 4070 Ti SUPER 16 GB，`-ngl -1` 全部 66/66 层卸载 |
| CPU / RAM | 2 线程 / 16；常驻内存 ≈2 GB（mmproj 权重 + 0.39 GB 输入 embedding 留驻主机 + 计算缓冲） |
| 推理档位 | chat template 默认 `thinking = 1`（开启思考，保留推理内容） |
| 任务运行时长 | 54m48s（agentic 编码会话） |

`llama-server` 启动命令（等效还原，省略了文件路径类参数）：

```
llama-server -m Qwen3.8-27B-UD-IQ3_XXS.gguf -c 131072 -ngl -1 \
  --flash-attn on --cache-type-k q4_0 --cache-type-v q4_0 \
  --spec-type draft-mtp --no-mmproj-offload --cache-ram 0 \
  --no-context-shift --parallel 1 --threads 2 --jinja
```

## 资源占用说明

- **显存 ≈14.1 GiB**：会话日志中 llama.cpp 的 CUDA 分配合计为 13.45 GiB——模型权重 10020 MiB + KV 缓存 2304 MiB（q4_0，131072 cells × 16 层）+ MTP 草稿 KV 512 MiB + 计算/草稿缓冲 936 MiB；加上 CUDA/驱动上下文（按同机型 Inkling 会话实测标定 ≈0.6 GiB）得 ≈14.1 GiB。
- **内存 ≈2 GB**：`CUDA_Host` 权重镜像 398 MiB + 主机计算缓冲 168 MiB + 视觉编码器计算缓冲 248 MiB + mmproj-F16 权重 885 MiB + 运行时基线。
- 注意：当日 15:00 服务器进程结束后 NVIDIA 驱动（621.01 / WDDM）的显存遥测出现异常（`nvidia-smi` 恒报 0 MiB、CUDA 设备枚举失败），上表数字取自生成该页面的原始会话日志而非重载实测；重载模型后可用任务管理器直接复核。

> 注意：UD-IQ3_XXS 是 ~3.2 bit 的激进量化，KV 取 q4_0 是为了在 16 GB 显存里塞下 27B 模型 + 128K 上下文 + MTP 草稿。量化档位、上下文长度与资源占用强相关，本页产出对应的是这一组特定参数。

## 与 Inkling 版对比

| | 本页（Qwen3.8-27B） | [gameboy-3d](../gameboy-3d/index.html)（Inkling-2-Mini） |
|---|---|---|
| 任务时长 | 54m48s | 49 min |
| 权重 | UD-IQ3_XXS · 10.18 GiB | UD-IQ3_XXS · 10.86 GiB |
| 上下文 | 128K（KV q4_0） | 144K（KV q8_0） |
| 推测解码 | MTP 草稿（模型内置） | n-gram mod 24/48/64 |
| 显存 / 内存 | ≈14.1 GiB / ≈2 GB | ≈14.7 GiB / ≈1.5 GiB |
| 依赖 | three.js 本地打包，离线可用 | three.js CDN，需联网 |
