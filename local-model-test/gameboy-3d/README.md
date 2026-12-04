# Game Boy — Retro Handheld 3D

单页 WebGL 交互展示，浏览器标题是 `Game Boy — Retro Handheld 3D`。页眉第一行是 Game Boy / Handheld Study，主标题是 *Small machine. Big time.*，分类文字把复古 8-bit 掌机写成四色绿屏 LCD、Z80 与一套硬装配体：160×144 像素的单色矩阵、可按压的 D-pad 与手柄键、顶边的电源拨片，以及屏幕上跑着的一小段原生动画场景（星空 + 跳跃的机器人 + HUD）。

## 文件

| 文件 | 说明 |
|---|---|
| `index.html` | 页面本体。HTML、CSS 和脚本都在这一个文件里。 |
| `README.md` | 本说明。 |

## 如何打开

页面用 `<script type="importmap">` 从 jsdelivr（`three@0.170.0`）导入 three.js，因此**需要网络**，并且**需要通过 http(s) 访问**——直接双击 `file://` 下的 `index.html` 会被浏览器拦下模块加载。推荐做法：

- 用任意静态文件服务器在仓库根目录启动，例如 `npx serve .` 或 `node` 自己的小服务器，然后打开 `http://127.0.0.1:<端口>/local-model-test/gameboy-3d/index.html`。
- 或者访问 https://reports.bluemeat.work/local-model-test/gameboy-3d/index.html
- 需要一个支持 WebGL2 / ES modules 的现代浏览器。脚本被关闭或缺少网络时，Loader 在约 12 秒后显示：Still loading — check your connection.

线上路径按仓库相对路径对应：

- https://reports.bluemeat.work/local-model-test/gameboy-3d/
- https://reports.bluemeat.work/local-model-test/gameboy-3d/index.html

首页目录另行维护，不在本页更新。

## 交互

- 在空白处拖拽：环绕旋转机身（OrbitControls，角度受限，阻尼平滑）。
- 滚轮 / 双指捏合：缩放，距离限制在 20 到 70。
- 面板：5 种机身色板（Classic / Ember / Surf Teal / Midnight / Gold），切换后机身、边框、塑料部件和页面强调色同步变化；Auto-rotate 开关；Reset view 恢复默认视角；Screen 开关屏幕模拟。
- 3D 模型本身可按压（射线拾取）：顶部电源拨片、左下 D-pad、右下 A / B 手柄键——按下时机身部件向内凹陷、对应动作立即触发。电源拨片是纵向弹簧动画，不受普通前后向 spring 影响。
- 键盘：Space / B 跳跃、A 粒子爆发、← / → 轻推机器人、P 开/关电源。
- 屏幕约 12 fps 更新：水平缓慢移动的星场、机器人角色（重力 560 px/s²，接地加分）、地面带与粒子、HUD（HI / SC）、扫描线，以及爆发闪光与非工作白光映射。系统开启 `prefers-reduced-motion: reduce` 时，自动旋转与浮动动画关闭。
- Reset view 把摄像机和视角目标恢复到初始状态。

## 外部依赖

- three.js 0.170.0（jsdelivr CDN，含 `examples/jsm/controls/OrbitControls.js` 与 `examples/jsm/geometries/RoundedBoxGeometry.js`），经 `importmap` 引入。
- 无其他运行时依赖：没有网络字体、图片或音频，页面自身不请求任何本地静态资源。LCD 贴图是运行时由 `<canvas>` 生成的 `CanvasTexture`。

## 画面是怎么生成的

这些数字都来自 `index.html` 里的脚本，不是另行测量的设备数据。

- 机身：`RoundedBoxGeometry`，长 16.0 × 宽 8.85 × 厚 2.35（圆角 0.62），简化样式 + 内嵌边框面板。
- 屏幕：160×144 逻辑分辨率的 `<canvas>`，nearest 筛选，画到 6.55 × 4.98 的平面上；偏绿色的 4 色阶是屏幕里所有颜色的来源。
- 光照：hemi 环境光 + 主光（键光，2048 解像度阴影图）+ 冷色斜边光 + 暖色补光；地面是一块 `ShadowMaterial` 加一层径向渐变落底。场景用 `ACESFilmicToneMapping` + `SRGBColorSpace`，环境反射来自一张 1024×512 的等距画布纹理。
- 其余零件以普通几何体拼装：D-pad（十字交叉臂 + 中心圆筒）、A/B 椭圆按钮（圆柱 + 缩放）、Select/Start 药丸（`RoundedBox` 低高度）、顶边电源拨片、槽位凹槽、扬声器网格贴图（512×176 画布）、机身两颗螺丝，贴纸（「GAME · BOY」，画布生成）横在机身中央。
- 相机 27° fov；默认视角位于 (7.5, 3.4, 41)，目标 (0, -0.3, 0)。

## 开发与部署模型

本页面（`index.html` 的全部 HTML / CSS / WebGL 脚本）由本机部署的 **unsloth/Inkling-2-Mini-GGUF** 以 agentic 编码会话开发：模型经 Unsloth Studio 的 OpenAI 兼容接口（端口 8888）接入 ZCode，自主读写文件、执行命令完成整页代码，之后由另一会话完成提交部署。页面上新增的 "Local model" 面板按钮可展开一张同款风格的部署参数卡。

当前部署参数（2026-12-04 实测）：

| 项目 | 值 |
|---|---|
| 编排服务 | `unsloth studio --api-only -H 127.0.0.1 -p 8888`（unsloth-studio v0.1.926-beta） |
| 推理后端 | Unsloth 构建的 llama.cpp `llama-server` |
| 权重量化 | UD-IQ3_XXS（Unsloth Dynamic，3.0625 bpw），权重 10.86 GiB + mmproj-F16 0.60 GiB |
| KV 缓存 | q8_0（K、V 均是），flash-attn 开 |
| 上下文 | `-c 147712`（原生 1M，按显存 fit），`--no-context-shift`，单 slot |
| 推测解码 | `--spec-type ngram-mod`，n-match 24 / n-min 48 / n-max 64 |
| GPU | RTX 4070 Ti SUPER 16 GB，`-ngl -1` 全层卸载，实测显存占用 ≈14.7 GiB |
| CPU / RAM | 2 线程，进程常驻内存 ≈1.5 GiB |
| 推理档位 | `reasoning_effort: high`（chat template 参数） |
| 任务运行时长 | 49 分钟（agentic 编码会话） |

`llama-server` 启动命令（省略了文件路径类参数）：

```
llama-server -m Inkling-2-Mini-UD-IQ3_XXS.gguf --port 2096 --parallel 1 \
  --flash-attn on --no-context-shift -c 147712 --alias unsloth/Inkling-2-Mini-GGUF \
  -ngl -1 --fit off --metrics --threads 2 --jinja \
  --cache-type-k q8_0 --cache-type-v q8_0 \
  --spec-type ngram-mod --spec-ngram-mod-n-match 24 \
  --spec-ngram-mod-n-min 48 --spec-ngram-mod-n-max 64 \
  --chat-template-kwargs '{"reasoning_effort": "high"}' \
  --mmproj mmproj-F16.gguf --cache-ram 0 --ctx-checkpoints 0 --load-mode none
```

> 注意：量化档位与运行参数直接决定输出质量和可用上下文。UD-IQ3_XXS 是 ~3 bit 的激进量化，KV 取 q8_0 是为了把 144K 上下文塞进 16 GB 显存——换成更高精度量化或更大的上下文，生成质量、速度和资源占用都会明显不同，本页的产出对应的是这一组特定参数。
