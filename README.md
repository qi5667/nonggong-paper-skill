# paper-skill

面向中文理工农科核心期刊（如《农业工程学报》）与国际地学/农业期刊（如 *Geoderma*、*ESSD*）的全流程学术论文写作、科研图表与地图制作、双栏 Word 排版、去 AI 化精修及独立审稿闭环 Agent Skill（兼容 Antigravity 与 Codex）。

## 目录结构

```text
paper-skill/
├── SKILL.md                               # 总控入口：触发规则、全局铁律、任务路由与交付核验清单
└── references/
    ├── 01-drafting-and-structure.md       # 章节设计、初稿起草、公式克制与代码/数据/国标溯源规范
    ├── 02-figures-and-maps.md             # 科研统计图、可编辑 PPT 模型架构图与 ArcGIS Pro 专题地图规范
    ├── 03-word-typesetting.md             # 双栏 Word 排版、消除大面积留白、模板保真与逐页核验规程
    ├── 04-polishing-and-abstract.md       # 去 AI 化精修清单、自创词禁用对照表与四段式摘要模板
    └── 05-adversarial-review.md           # 独立审稿人 7 维逐句核查清单、分级意见模板与二轮复审闭环
```

## 核心特性

- **按需分层加载（Progressive Disclosure）**：主入口 `SKILL.md` 保持精简，按所处写作阶段按需读取对应 `references/` 手册，节省上下文开销。
- **证据溯源优先**：强制数值、变量名、指数公式、空间边界与文献结论逐项溯源，严禁臆造术语、混淆统计口径、SHAP 因果越界或夸大测试集作用域。
- **出版级图表与双栏版面**：覆盖 600 dpi 统计图、可编辑 PPT 架构图、ArcGIS Pro 连续渐变与分位数拉伸制图，以及消除双栏大面积留白的实操策略。
- **对抗式审稿闭环**：审改分离、逐句分级输出修改意见，并通过二轮复审销号机制捕获改写引入的新问题。

## 安装方式

### Antigravity（全局生效）

将本仓库克隆至 `~/.gemini/config/skills/paper`：

```bash
git clone https://github.com/<your-username>/paper-skill.git ~/.gemini/config/skills/paper
```

### Codex（全局生效）

将本仓库克隆至 `~/.codex/skills/paper`：

```bash
git clone https://github.com/<your-username>/paper-skill.git ~/.codex/skills/paper
```

### 项目工作区级生效

将本仓库克隆至目标项目根目录下的 `.agents/skills/paper`：

```bash
git clone https://github.com/<your-username>/paper-skill.git .agents/skills/paper
```
