# MeloEQ

> 一个 56 KB 的单文件网页版 EQ 调音台：拖曲线、改参量、导预设、生成 Equalizer APO 配置，还能让 AI 帮你调音。

打开 `index.html` 就能用。无需安装、无后端、无网络请求、无第三方依赖。

![MeloEQ 界面](docs/screenshot.png)

## 功能

- **参量 EQ**：10 段起（31 Hz – 16 kHz），可增删到 4–20 段；每段可改中心频率 Fc、Q 值和增益。
- **两种调法**：直接拖动曲线上的圆点；或点下方数值弹出 −12…+12（0.5 dB 步进）选择面板，`±` 按钮继续保留。
- **真实曲线**：曲线按 RBJ peaking 公式逐段叠加计算，圆点始终贴在总响应上；悬停频点文字可看「本段增益 / 该频点总响应」。
- **6 套通用预设**：开箱即用，见下表。
- **预设导入导出**：单预设 `.meloeq.json`、预设包 `.meloeq-pack.json`；支持拖拽导入、多选导入、重名自动加 `(2)`、兼容旧格式 `omeneq-preset`。
- **Equalizer APO 配置**：一键生成 / 复制 / 下载 `meloeq.txt`，`Preamp` 自动按曲线峰值计算（含高 Q 局部加密采样与 0.15 dB 余量），不削波。
- **AI 调音**：点「AI 调音」→ 复制一段带当前曲线和约束的提示词 → 发给任意 AI → 把返回的 JSON 贴回页面，自动存成「我的预设」。
- **响应式**：窄屏自动单列、数值条折行。
- **纯本地**：所有数据只在浏览器 localStorage 里，不上传任何地方。

## 内置预设

| 预设 | 适合 | 做法 | 自动前级 |
|---|---|---|---|
| **流行 · 人声前置**（默认） | 华语流行、人声为主 | 低频 +1.5~2.5、250 Hz 挖 −3.5 去糊、2 kHz +2.5 推人声、高频轻提 | −2.9 dB |
| **重低音 · 氛围** | 电子、说唱、电影原声 | 62–125 Hz 抬 +3.5~4.5，中频不动，高频小补 | −5.6 dB |
| **清澈 · 高解析** | 器乐、女声、原声 | 低频略收，4–16 kHz 抬 +2~+3 提细节和空气感 | −3.2 dB |
| **温暖 · 耐听** | 长时间听、怕累耳 | 125–500 Hz 微抬，高频一路收，柔和不刺 | −2.5 dB |
| **夜间 · 小音量** | 深夜、音量低于 30% | 等响补偿：低频 +3、高频 +2，中频略退 | −3.1 dB |
| **平直 · 参考** | A/B 对比基准 | 全部归零 | 0.0 dB |

## 快速开始

1. 下载 `index.html`，双击用 Chrome / Edge / Firefox 打开（或直接访问 GitHub Pages 在线版）。
2. 在左侧选一个预设，或拖动圆点 / 点数值微调；调好后点「保存当前为我的预设」。
3. 点「下载 APO 配置」得到 `meloeq.txt`，放进 `C:\Program Files\EqualizerAPO\config\`，并在同目录 `config.txt` 末尾加一行：

   ```
   Include: meloeq.txt
   ```

   Equalizer APO 会自动重载配置，此后系统里所有经过该输出设备的声音（音乐播放器、浏览器、游戏）都会套用这条 EQ。
4. 以后每次调完，再点一次「下载 APO 配置」覆盖 `meloeq.txt` 即可，约 0.5 秒生效。

> 本页面负责编辑与导出，**本身不直接改变系统声音**；要作用于桌面音频，需要先安装 [Equalizer APO](https://sourceforge.net/projects/equalizerapo/)（一次即可）。装之前建议把电脑自带的音效增强（如 DTS / 杜比）设为关闭或平直，避免叠加。

## 预设文件格式

```json
{
  "format": "meloeq-preset",
  "version": 1,
  "name": "流行 · 人声前置",
  "description": "通用 · 人声靠前、低频有量、高频不刺",
  "target": "universal",
  "bands": [
    { "f": 31, "q": 1.4, "g": -3 },
    { "f": 62, "q": 1.4, "g": 1.5 }
  ],
  "app": "MeloEQ 0.1 (html)",
  "createdAt": "2026-12-31T05:00:00.000Z"
}
```

- `bands` 支持 4–20 段；`f` 20–20000 Hz，`q` 0.1–20，`g` −12…+12（0.5 步进）。
- 导出全部时使用 `format: "meloeq-pack"`，`presets` 为数组。
- 导入时会校验并清洗（控制字符、越界增益、重复频点），不合法直接拒绝。

## AI 调音怎么用

![AI 调音弹窗](docs/ai-tune.png)

1. 点右上角「AI 调音」，用输入框或快捷标签描述听感（如「中频有点糊，低频不够沉」），可选听音设备。
2. 点「复制调音请求」，把复制的内容发给任意 AI 对话。
3. 把 AI 回复里的 JSON（带不带 ```` ``` ```` 代码块都行）贴到第 3 步输入框，点「应用为我的预设」。

请求里已包含当前曲线 JSON、听感反馈、输出格式和 7 条调音约束，AI 返回的预设会经过和导入相同的校验。

## 安全与隐私

- 无任何 API key、密钥或账号信息；页面不发起任何网络请求（没有 `fetch` / `XHR` / `WebSocket` / 外链资源）。
- 唯一的外部交互是用户主动点击后的剪贴板写入、文件下载与本地文件读取。
- 数据仅存于 localStorage 的两个键：`meloeq.custom.v1`（自定义预设）与 `meloeq.state.v1`（当前曲线）。

## 已知限制

- 页面本身不直接控制桌面音频，需要配合 Equalizer APO 使用。
- 使用 WASAPI 独占模式的播放器不经过 Equalizer APO，不受影响也不受控制。
- 自定义预设存在浏览器 localStorage 里，与打开地址绑定：换浏览器、清缓存、换地址会读不到。内置 6 个预设写死在文件里不受影响，建议用「导出全部」备份。
- 未内置桌面版实时接管能力。

## English

MeloEQ is a single-file, dependency-free HTML parametric EQ editor. Drag the curve, edit Fc/Q/gain, import/export presets as JSON, and export a ready-to-use [Equalizer APO](https://sourceforge.net/projects/equalizerapo/) config with automatic preamp headroom. An "AI tuning" dialog builds a structured prompt from the current curve so any AI chat can propose the next preset. No API keys, no network calls, everything stays in your browser.

## License

[MIT](LICENSE)
