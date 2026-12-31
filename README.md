# IMZYW · YWave Open-Source Tools & MCP Suite

> **纯本地、零第三方依赖的开源 AI 创作与开发实用工具箱（MIT License）**  
> Zero-dependency CLI tools, MCP Servers, and browser utilities for AI video creators & AI subscription troubleshooting.

---

## 🛠️ 开源旗舰工具与官方 MCP 注册表矩阵

全部发布于 **[npm (`~imzyw`)](https://www.npmjs.com/~imzyw)** 与 **[Anthropic Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=imzyw)**，零第三方依赖，一行 `npx -y` 即刻接入 Claude Desktop / Claude Code / Cursor / Codex / Cline：

| 工具 / MCP Server | 核心实用能力 | 一行安装 (`npm` / 官方 MCP 注册表) | 目录与在线工具 |
| :--- | :--- | :--- | :--- |
| **[`imzyw/jianying-capcut-draft-mcp`](https://github.com/imzyw/jianying-capcut-draft-mcp)** | 扫描本地 AI 视频/图片/配音/SRT 字幕，一键组装 **剪映专业版 5.x/6.x（CapCut Desktop）多轨草稿** + **DaVinci Resolve / Premiere `.fcpxml` v1.9** + **`.edl`**，内置草稿重叠与缺文件体检、20 镜预算算账（6 项 MCP 工具） | `npx -y jianying-capcut-draft-mcp`<br>`io.github.imzyw/jianying-capcut-draft-mcp` | [npm](https://www.npmjs.com/package/jianying-capcut-draft-mcp) · [Glama](https://glama.ai/mcp/servers/imzyw/jianying-capcut-draft-mcp) · [在线生成器](https://imzyw.github.io/jianying-capcut-draft-mcp/) |
| **[`imzyw/ai-subscription-doctor`](https://github.com/imzyw/ai-subscription-doctor)** | 本地只读零凭据检测 OpenAI / Claude / Gemini / Grok 连通性与 403 地区限制；一键导出 **Clash / Mihomo / Shadowrocket / Surge / Sing-box 防封分流规则**；离线秒查 **57 条 AI 订阅支付与风控报错库**（5 项 MCP 工具） | `npx -y ai-subscription-doctor`<br>`io.github.imzyw/ai-subscription-doctor` | [npm](https://www.npmjs.com/package/ai-subscription-doctor) · [Glama](https://glama.ai/mcp/servers/imzyw/ai-subscription-doctor) · [在线排障箱](https://imzyw.github.io/ai-subscription-doctor/) |
| **[`ywave-ai-video-mcp`](https://github.com/yuanweizhang94-crypto/ywave-ai-video-mcp)** | 实时同步近 12h 成功率与模型健康路由、多集短剧算力预算、Open v1 代码生成与直接出图/出片/配音/超分（11 项 MCP 工具） | `npx -y ywave-ai-video-mcp`<br>`com.imzyw.studio/ywave-ai-video-mcp` | [npm](https://www.npmjs.com/package/ywave-ai-video-mcp) · [Glama](https://glama.ai/mcp/servers/yuanweizhang94-crypto/ywave-ai-video-mcp) |
| **[`ywave-studio-kit`](https://github.com/yuanweizhang94-crypto/ywave-studio-kit)** | 一帧漫剧工坊：开源 AI 漫剧分镜批量 CLI（断点续跑）+ 11 项可执行 MCP + Agent Skill + 浏览器工作台 | `npx -y ywave-studio-kit`<br>`com.imzyw.studio/ywave-studio-kit` | [npm](https://www.npmjs.com/package/ywave-studio-kit) · [Glama](https://glama.ai/mcp/servers/yuanweizhang94-crypto/ywave-studio-kit) · [在线工作台](https://yuanweizhang94-crypto.github.io/ywave-studio-kit/) |
| **[YWave Global Studio Remote MCP](https://studio.imzyw.com/api)** | 云端托管 16 项 Streamable HTTP MCP + 浏览器无限画布（19 类节点 / 30x 并发 / 一键导出 CapCut & DaVinci 时间线） | `https://studio.imzyw.com/api/mcp`<br>`com.imzyw.studio/ywave-global-studio` | [Glama Connector](https://glama.ai/mcp/connectors/com.imzyw.studio/ywave-global-studio) · [Canvas](https://studio.imzyw.com/canvas) |

---

## 📚 配套实战文档与平台入口

- **IMZYW 笔记（250 页 AI 订阅排坑与 AI 视频实测独立站）**：[https://gpt.imzyw.com/](https://gpt.imzyw.com/)
- **YWave 国内 AI 视频公开价目与算账器**（稳定高速一口价：Seedance 2.6 Flash ¥1.90/¥2.80 · 2.6 720P ¥4.20 · 2.5 ¥2.90/¥4.10 · HappyWan 45s ¥3.90 起 · 无限画布 18 项原生 MCP · ¥10 起充永不过期 · 支持企业开票）：[https://ai.gptyw.pro/video.html](https://ai.gptyw.pro/video.html)
- **YWave Global Infinite Canvas & Hosted 16-Tool MCP (EN / RU · $5 Trial · Card / Apple Pay · 5-Chain USDT (TRC20/BEP20/Arbitrum/Polygon/Solana) +5% Bonus)**：[https://studio.imzyw.com/canvas](https://studio.imzyw.com/canvas)
- **YWGPT 自助订阅商城**：[https://gptyw.pro/](https://gptyw.pro/)
- **配套开源漫剧批量分镜工作台（「一帧漫剧工坊」）**：[`yuanweizhang94-crypto/ywave-studio-kit`](https://github.com/yuanweizhang94-crypto/ywave-studio-kit)

### 🔥 2027 旗舰实测指南（中 / EN / RU）

- **中文｜AI 漫剧稳池高速产线 + 无限画布一键导剪映草稿（20 镜 ¥78.60 账本）**：[https://gpt.imzyw.com/guides/ai-video-stable-fast-30s-flat-rate-infinite-canvas-jianying-2027.html](https://gpt.imzyw.com/guides/ai-video-stable-fast-30s-flat-rate-infinite-canvas-jianying-2027.html)
- **中文｜2027 三大 AI 会员安全直充避坑总表（ChatGPT / Codex / Gemini 5TB / Grok Plus）**：[https://gpt.imzyw.com/guides/chatgpt-plus-pro-gemini-5tb-grok-plus-safe-recharge-guide-2027.html](https://gpt.imzyw.com/guides/chatgpt-plus-pro-gemini-5tb-grok-plus-safe-recharge-guide-2027.html)
- **English｜Stable & Fast Flat-Rate AI Video ($5 Trial + 5-Chain USDT +5% Bonus)**：[https://gpt.imzyw.com/guides/buy-seedance-2-6-kling-credits-5-dollar-trial-5-chain-usdt-2027.html](https://gpt.imzyw.com/guides/buy-seedance-2-6-kling-credits-5-dollar-trial-5-chain-usdt-2027.html)
- **Русский｜Стабильный AI-видео продакшн ($5 старт + USDT 5 сетей TRC20/BEP20/Arbitrum/Polygon/Solana)**：[https://gpt.imzyw.com/guides/oplata-seedance-2-6-usdt-5-setey-probnyy-paket-5-dollarov-2027-ru.html](https://gpt.imzyw.com/guides/oplata-seedance-2-6-usdt-5-setey-probnyy-paket-5-dollarov-2027-ru.html)
