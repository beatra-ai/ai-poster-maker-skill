# AI Poster Maker Skill

[English](./README.md) | 简体中文 | [日本語](./README.ja.md)

> 👉 也看看 [AI Logo Maker Skill](https://github.com/beatra-ai/ai-logo-maker-skill)

把一段活动描述、一张产品照片或品牌参考图，做成活动海报、宣传 banner 或社交媒体配图，视觉层级清晰、风格贴合品类，并预留文字区域，在 Claude Code、Cursor、Codex、Windsurf、Cline 或 OpenClaw 里直接完成。

> [!IMPORTANT]
> 生成需要 [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-poster-maker-skill) 账号并消耗积分，安装本身不收费。

| 问题 | 回答 |
| --- | --- |
| **能做什么** | 将一段活动描述、一张产品照片或品牌参考图，转化为抓人眼球的活动海报、宣传 banner 或社交媒体配图，搭配清晰视觉层级、按品类匹配的风格和预留文字区域。 |
| **底层模型** | Qwen Image 3.0、MiniMax H3 Image、Qwen Image 2.0 Fast、Qwen Image 3.0 Pro、GPT Image 2.5 Flare、GPT Image 2.5 Sunburst、GPT Image 2、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、Gemini Nano Banana 3、Wan 3.0 Video、Wan 2.7、MiniMax H3、Seedance 2.0 Mini、HappyHorse 1.1、Seedance 2.0 Fast、Seedance 2.0、Wan 3.0 Video Prime、Seedance 2.5、HappyWan、HappyWan Prime |
| **运行要求** | Python 3.10+，以及能加载 `SKILL.md` 的 Agent |
| **费用** | 安装免费。Beatra 新账号赠送 600 初始积分（不过期）。支持单次购买、不自动续费（国际站 Starter $9.90 含 17,000 积分/30 天，加量包 $5 起永不过期；中国站 ¥29 起）。仅在你明确要求该次生成或批准确认卡后才扣费。 |
| **支持的 Agent** | Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw |

<p align="center"><img src="assets/hero.webp" width="800" alt="根据简短需求生成的三张 2:3 海报：虚构独立音乐之夜 Marigold Static 的活动海报、虚构烘焙店 Little Quince Bakehouse 的秋季新品海报，以及虚构开发者聚会 Tidelane Dev Meetup 的极简海报。由 Beatra AI 生成。"></p>

*根据简短需求生成的三张 2:3 海报：虚构独立音乐之夜 Marigold Static 的活动海报、虚构烘焙店 Little Quince Bakehouse 的秋季新品海报，以及虚构开发者聚会 Tidelane Dev Meetup 的极简海报。由 Beatra AI 生成。*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`poster-design-studio`](skills/poster-design-studio) | [SKILL.md](skills/poster-design-studio/SKILL.md) | 0.2.8 |

本仓库由 [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/poster-design-studio) 自动发布，问题请到那里反馈。

该 Skill 也常被称为 `ai-poster-maker`（安装名为 `poster-design-studio`）。

## 安装

直接连接 Beatra 远程 MCP 服务（支持标准 MCP OAuth 浏览器登录授权，SSH/容器环境可用[设备码连接](https://docs.beatra.cn/zh/docs/agent-connect?utm_source=github&utm_medium=flagship&utm_campaign=ai-poster-maker-skill)）：

```bash
claude mcp add --transport http beatra https://mcp.beatra.ai/mcp
```

使用 [`skills`](https://skills.sh) CLI：

```bash
npx skills add beatra-ai/ai-poster-maker-skill
```

作为 Claude Code 插件：

```bash
claude plugin marketplace add beatra-ai/ai-poster-maker-skill
claude plugin install poster-design-studio@ai-poster-maker-skill
```

作为 Codex 插件：

```bash
codex plugin marketplace add beatra-ai/ai-poster-maker-skill
codex plugin add poster-design-studio@ai-poster-maker-skill
```

作为 GitHub Copilot CLI 插件：

```bash
copilot plugin marketplace add beatra-ai/ai-poster-maker-skill
copilot plugin install poster-design-studio@ai-poster-maker-skill
```

作为 Gemini CLI 扩展：

```bash
gemini extensions install https://github.com/beatra-ai/ai-poster-maker-skill
```

作为 Antigravity CLI 插件：

```bash
agy plugin install https://github.com/beatra-ai/ai-poster-maker-skill
```

使用 GitHub CLI：

```bash
gh skill install beatra-ai/ai-poster-maker-skill poster-design-studio
```

也可以克隆本仓库，把 `skills/poster-design-studio` 复制到 `~/.claude/skills/`（Claude Code）、`~/.cursor/skills/`（Cursor）、`~/.agents/skills/`（Codex）、`~/.codeium/windsurf/skills/`（Windsurf）、`~/.cline/skills/`（Cline）或 `~/.openclaw/skills/`（OpenClaw）。

或者把下面这段话发给你的 Agent：

```text
从 https://github.com/beatra-ai/ai-poster-maker-skill 安装 poster-design-studio skill（目录 skills/poster-design-studio），然后按它的 SKILL.md 连接我的 Beatra 账号。
```

干净环境实测通过：Antigravity CLI (2026-11-09)。

## 输入与输出

| | 类型 | 格式 | 规格 |
| --- | --- | --- | --- |
| **输入** | 文本：活动、方案或产品描述，以及标题和信息 | — | — |
| **输入** | 图片：产品照片或品牌参考图（可选） | JPG、PNG | 单次最多 4 张 |
| **输出** | 图片：留好文字区域、画面丰富的海报、banner 或社交配图 | — | 2K；画幅 2:3、3:4、1:1、9:16、16:9 |

## 技术规格与输出限制

截至 2026-12-09。实时列表：https://docs.beatra.ai/zh/docs/models

- **上传** — 单个文件最大 100 MB；同时适用下方各模型的输入限制
- **文生图** — 11 个模型（Qwen Image 3.0、MiniMax H3 Image、Qwen Image 2.0 Fast、Qwen Image 3.0 Pro、GPT Image 2.5 Flare、GPT Image 2.5 Sunburst、GPT Image 2、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、Gemini Nano Banana 3）；PNG；单次最多 4 张；画布最大 67.1 MP
  - 67.1 MP（8K 档）：Gemini Nano Banana 3（单次 1 张）
- **图生图** — 11 个模型（Qwen Image 3.0、Qwen Image 2.0 Fast、MiniMax H3 Image、Qwen Image 3.0 Pro、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、GPT Image 2.5 Flare、GPT Image 2.5 Sunburst、GPT Image 2、Gemini Nano Banana 3）；PNG；单次最多 4 张；画布最大 67.1 MP
  - 67.1 MP（8K 档）：Gemini Nano Banana 3（单次 1 张）
  - 输入图片：单次最多 4 张，每张 10–20 MB；BMP、GIF、JPEG、PNG、TIFF、WEBP
- **图片编辑** — 8 个模型（Qwen Image 3.0、Qwen Image 2.0 Fast、MiniMax H3 Image、Qwen Image 3.0 Pro、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、Gemini Nano Banana 3）；PNG；单次最多 4 张；画布最大 67.1 MP
  - 67.1 MP（8K 档）：Gemini Nano Banana 3（单次 1 张）
  - 输入图片：单次最多 4 张，每张 10–20 MB；BMP、GIF、JPEG、PNG、TIFF、WEBP
- **图生视频** — 11 个模型（Wan 3.0 Video、Wan 2.7、MiniMax H3、Seedance 2.0 Mini、HappyHorse 1.1、Seedance 2.0 Fast、Seedance 2.0、Wan 3.0 Video Prime、Seedance 2.5、HappyWan、HappyWan Prime）；480p 至 4K；2–45 秒；画幅 16:9、1:1、21:9、3:4、4:3、9:16；MOV、MP4
  - 4K：Seedance 2.0，最长 15 秒
  - 45 秒：HappyWan、HappyWan Prime，最高 1080p
  - 原生音频：Wan 2.7、MiniMax H3

## 为什么用 Beatra，而不是直接调用模型 API

- **一个账号用到本 skill 的全部模型** — 文生图 11；图生图 11；图片编辑 8；图生视频 11（Qwen Image 3.0、MiniMax H3 Image、Qwen Image 2.0 Fast、Qwen Image 3.0 Pro、GPT Image 2.5 Flare、GPT Image 2.5 Sunburst、GPT Image 2、Wan Image 2.7 Fast、Qwen Image 2.0 Pro、Wan Image 2.7 Pro、Gemini Nano Banana 3、Wan 3.0 Video、Wan 2.7、MiniMax H3、Seedance 2.0 Mini、HappyHorse 1.1、Seedance 2.0 Fast、Seedance 2.0、Wan 3.0 Video Prime、Seedance 2.5、HappyWan、HappyWan Prime）（截至 2026-12-09），一次 Beatra 登录即可使用，不必分别管理各家模型的 key。
- **花不花钱由你决定** — 只有你明确要求这次生成，或批准显示实时积分估算的确认卡后才会付费。
- **先策划，再生成** — skill 先帮你规划、指导和检查，再在 Beatra 上生成。
- **文件可以核验** — `skills/` 下的每个文件都与 cdn.beatra.ai 上的发布归档逐字节一致，每次推送前用 SHA-256 校验；另外只多一个 `install-source.json`，标明这份来自 GitHub。
- **更新由你掌控** — 不含自更新程序；用安装时的工具更新。
- **在你的 Agent 里运行** — Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw。

## 你能得到什么

- **为吸引注意力而生** — 清晰的视觉层级把一个焦点主体放在视觉中心，搭配干净的预留文字区域，让大标题和详情完美落地，不与画面冲突。
- **按品类匹配风格** — 科技风干净未来感，美食风温暖诱人，音乐风活力四射，时尚风杂志感大胆。海报风格自动匹配你的主体品类。
- **任意画布，任意场景** — A 系列印刷宣传单、1:1 社交方图、9:16 快拍、16:9 banner、2:3 / 3:4 标准海报——一份简报，按印刷或社交选择合适的画布。

## 适用场景

- **活动与音乐海报** — 活力四射的活动海报与音乐节海报，搭配大标题区域、单一表演者或主视觉，以及结构化的日期场地信息块。
- **电影与产品发布会海报** — 戏剧化光效与片名区域的影院级电影海报，加上干净未来感、把产品放在视觉中心的产品发布会海报。
- **促销宣传单与宣传 banner** — 温暖诱人的促销宣传单和高对比度宣传 banner，搭配主推优惠区域、产品支撑和清晰的行动号召。
- **社交媒体配图** — 平台原生 1:1、9:16、16:9 社交配图，单一焦点主体、大块预留文字区域和高对比度可读性。

## 常见问题

### 只用一段主题描述就能生成海报吗？

可以。描述你的活动、促销、电影或活动方案以及风格方向，工具会从描述生成完整的海报视觉，搭配你选择的画布和预留文字区域。

### 能把产品照片变成发布会海报吗？

可以。上传产品照片，工具会把它转化为精致的发布会海报，搭配干净背景、品牌色彩风格和预留文字区域，用于放置标题和日期。

### 海报会留出放标题和详情的位置吗？

会的。每张海报都预留干净的文字区域——上部、居中或下部——用来放标题、日期和行动号召。

### 能只修海报的某个区域吗？

可以。上传海报，说明要修的地方——杂物角落、色温或标题对比度——就在你的海报上修改这一处。

## 更新与安全

自 2026 年 10 月的版本起，本 skill 不再包含自更新程序：它只运行你安装的文件，从不自行替换。
请用安装时的工具更新——`npx skills update poster-design-studio` 或 `gh skill update poster-design-studio`。
详见 skill 内的 `references/updates-and-security.md`。

## 许可证

本仓库的 Skill 文件（`SKILL.md`、参考文档和脚本）与本 README 采用 [MIT-0](LICENSE) 许可：可自由使用、修改和再分发，包括商用，无需署名。

内容生成在 Beatra 云端完成，适用 [Beatra 服务条款](https://www.beatra.cn/terms?utm_source=github&utm_medium=flagship&utm_campaign=ai-poster-maker-skill)。

## 相关链接

- Skill 详情页 — https://www.beatra.cn/skills/poster-design-studio?utm_source=github&utm_medium=flagship&utm_campaign=ai-poster-maker-skill
- 官网 — https://www.beatra.cn?utm_source=github&utm_medium=flagship&utm_campaign=ai-poster-maker-skill
- 文档 — https://docs.beatra.cn?utm_source=github&utm_medium=flagship&utm_campaign=ai-poster-maker-skill
- 控制台 — https://console.beatra.cn
- 给 AI Agent 读的说明 — https://www.beatra.cn/llms.txt （索引）· https://www.beatra.cn/llms-full.txt （全部 skill 合成一个文件）

- 微信小程序 — 国内用户微信扫码使用

<img src="assets/beatra-mini-program-qr.jpg" alt="Beatra 微信小程序码" width="160">
