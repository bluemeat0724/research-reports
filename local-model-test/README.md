# local-model-test

本地部署模型生成的页面产出归类。每个子目录都是一份可直接在浏览器打开的静态页面，线上地址使用同一相对路径，站点是 https://reports.bluemeat.work/ 。

根目录 `index.html` 的分类首页另行维护，不由本文件更新。

| 页面 | 路径 | 生成方式 | 说明 |
|---|---|---|---|
| Game Boy — Retro Handheld 3D | [gameboy-3d/index.html](gameboy-3d/index.html) | 本地部署 `unsloth/Inkling-2-Mini-GGUF`（agentic 编码会话，运行 49 分钟） | 复古掌机 Game Boy 的 WebGL 交互页面：可旋转的实体机身，四色绿屏动画，D-pad / A / B / 电源拨片可按压，5 种机身色板。依赖 CDN 的 three.js。页内「Local model」按钮可展开部署参数卡（显存 ≈14.7 GiB / 内存 ≈1.5 GiB），详见 [gameboy-3d/README.md](gameboy-3d/README.md)。 |
| Game Boy 3D · Qwen 本地生成 | [qwen-gameboy-3d/index.html](qwen-gameboy-3d/index.html) | 本地部署 `unsloth/Qwen3.8-27B-GGUF`（agentic 编码会话，运行 54m48s） | 同一掌机 3D 任务的另一份产出：深色 HUD 界面，机身色板、自动旋转与视角重置。`three.min.js` 随目录打包，离线可用。页内「本地模型」按钮可展开部署参数卡（显存 ≈14.1 GiB / 内存 ≈2 GB），详见 [qwen-gameboy-3d/README.md](qwen-gameboy-3d/README.md)。 |

两页为同一「Game Boy 3D」任务由不同本地模型生成的结果，便于横向对比。
