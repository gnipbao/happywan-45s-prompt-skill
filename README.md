# HappyWan 45s Video Prompt Skill

> 把一句模糊想法或传统 5–30 秒短提示词，一键重构为**三节拍、不崩脸、不拖沓、音画同步**的 45 秒单次直出电影级视频提示词。

本项目是一个开箱即用的 **Agent Skill**（兼容 Antigravity / Claude Code / Cursor / Codex），方法论提炼自 45 秒长视频提示词写作指南（`happy-wan.tv/zh/blog/happy-wan-prompt-guide`）及 Renoise 平台 **HappyWan**（原盲测代号 Black Falcon，现已正式发版）一线 6,000+ 积分全维度实测经验。

## 核心能力

- **1 + 3 + 1 三节拍导演架构**：`全局锚定 + 0–15s 铺垫与锁角 + 15–30s 动作升级 + 30–45s 高潮定格 + 声音说明书`，彻底解决 45 秒长视频后半段发呆、重复、跑偏。
- **单段单运镜控制**：明确景别、速度词与切镜信号（`切到：` vs `一个连续镜头，不切换`），告别运镜打架。
- **主体与环境锁死**：首段写全特征、后段复用统一简称，压低 45 秒长程漂移率。
- **原生声音与多语言口型规范**：台词引号绑定说话人、语种与语气，节点拟音对齐画面动作。
- **短提示词扩写 45 秒**：把现成的 10–30 秒热门提示词（如 Seedance 2.5 / Wan 3.0 爆款用例）平滑升级为 45 秒完整三幕大片，方便做同题对照测评。
- **现成模板与实测库**：内含 10 大行业 45 秒模板与全套 45 秒实测基准提示词。

## 目录结构

```text
happywan-45s-prompt-skill/
├── README.md
├── LICENSE
├── SKILL.md                              # 核心导演法则 + 7 大踩坑自检 + 工作流
└── references/
    ├── templates-8-scenarios.md          # 10 大行业可直接复制的 45 秒提示词模板库
    └── benchmark-prompts.md              # 实测 45 秒压轴大片与同题对比提示词精选
```

## 快速安装

```bash
git clone https://github.com/gnipbao/happywan-45s-prompt-skill.git

# Antigravity / 通用 Agent Skills
cp -r happywan-45s-prompt-skill ~/.gemini/config/skills/happywan-45s-prompt

# Claude Code / Codex
cp -r happywan-45s-prompt-skill ~/.agents/skills/happywan-45s-prompt
```

## 使用示例

安装后，在 Agent 对话中直接输入：
- `帮我写一条 45 秒的 HappyWan 咖啡广告提示词，带中文台词`
- `把这条 15 秒的雨夜打戏提示词，按 45 秒三节拍指南升级成完整大片`
- `帮我诊断一下这条 45 秒提示词为什么后半段人物变脸了`

## Author

- **知识猫 / [@gnipbao](https://x.com/gnipbao)**

## License

MIT
