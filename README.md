# report-visual-polish

面向 **HTML 数据展示看板** 与 **个人汇报 PPT** 的 AI Agent Skill，用于去除常见“AI 模板味”与冗余文案，落地克制配色、清晰信息主次、真实阅读与移动端交互体感。

当前发布版本：**v1.2.0**

## 适用场景

- **生成前约束**：在编写单文件 HTML 数据看板、汇报页或设计 PPT 版面前加载本技能，按内置预设与字数上限直接出稿。
- **成稿审校与改版**：输入已有 HTML 源码、页面截图或 PPT 版面，按「删文案 → 删装饰 → 统细节」三轮减法给出诊断清单与修订稿。

> 本技能专注视觉呈现、信息密度与终稿版面质量；数据口径与计算核对、模板化 PPT 批量生成由对应专用技能负责。

## 核心能力与规范亮点

| 维度 | 关键约束 |
| :--- | :--- |
| **版式与主次** | 单屏/单页单一视觉焦点；打破等大均分网格（如 `1:1:1:1.55` 或顶部单焦 Hero 主卡）；组间间距 ≥ 组内 2 倍；PPT 单页留白 ≥ 30%。 |
| **去模板化视觉** | 禁用卡片左侧无语义彩条、蓝紫赛博渐变、霓虹发光、玻璃拟态、重阴影、框套框与装饰性 Emoji；统一 `6px–12px` 克制圆角与 `1px` 平面细线分层。 |
| **语义配色与禁绿红线** | 全局禁用绿色系；已完成与达标状态统一采用 **深石板蓝 / 藏青灰系**，与高饱和交互亮蓝（`#2563EB`，仅限可点击钻取项）及异常橙红清晰区隔；正常项与 `0` 值退灰弱化。 |
| **文案字数硬封顶** | 严禁自动插入“AI 核心洞察摘要 / 行动建议”等大段废话；指标卡名 ≤ 8 字、卡内辅助说明 ≤ 2 行（每行 ≤ 18 字）、PPT 单页要点 ≤ 3–4 条（每条 ≤ 20 字）。 |
| **字体、对比度与触控** | 多用字重（`700 / 400`）分主次，混用字体 ≤ 2 种；正文及辅助灰字满足 WCAG **≥ 4.5:1**；数值列开启 `tabular-nums`；移动端可点击热区 **≥ 44×44px**，兼顾深色模式与打印样式。 |

## 内置两套 HTML 看板视觉预设

完整色彩 Token、微组件模式与检查点见 [references/checklist-and-examples.md](references/checklist-and-examples.md)：

1. **清爽功能风**：冷灰底（`#F4F5F7`）+ 零阴影平面白卡 + 粘性筛选条 + 非对称首屏，状态主色采用深石板蓝 `#243B53` / 浅石板蓝 `#9FB3C8`，适合多维筛选、矩阵对比与大盘钻取名单。
2. **暖纸简报风**：暖纸底（`#F4F3EF`）+ 暖白卡片 + 顶部 `56px` 单焦 Hero 大数主卡 + 100% 达标浅石板带（`#EEF3F8`），主完成色采用深石板蓝 `#1F3A56` 搭配暖橙进度色，适合单核心指标冲刺、每日通报与管理层一页简报。

## 安装与使用

本仓库根目录即为标准 Agent Skill 结构，可直接复制到任意支持 Agent Skills 的工具技能目录中使用：

```bash
# 示例：克隆到本机技能目录（按所用工具替换目标路径）
git clone https://github.com/NoNoliuliu/report-visual-polish.git ~/.codex/skills/report-visual-polish
```

常见适用工具目录示例：
- Codex：`~/.codex/skills/report-visual-polish`
- Claude Code：`~/.claude/skills/report-visual-polish`
- Antigravity：`~/.gemini/config/skills/report-visual-polish`

使用示例：
- `用 report-visual-polish 按清爽功能风帮我重构这个 HTML 数据看板，删掉多余解释文案并保证手机端可点击热区。`
- `用 report-visual-polish 审校这几页个人汇报 PPT，按优先级列出修改清单并给出精简后的页面要点。`

## 仓库结构

```text
.
├── SKILL.md                                # Skill 主规范与工作流
├── agents/
│   └── openai.yaml                         # Agent 调用元信息
├── references/
│   └── checklist-and-examples.md           # 正反对照、两套 HTML 预设与 PPT 检查点
├── README.md
└── LICENSE
```

## 许可协议

基于 [MIT License](LICENSE) 开源。
