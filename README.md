# 农工paper (`nonggong-paper`)

面向《农业工程学报》（*Transactions of the CSAE*）及地学/遥感/农科国际期刊（如 *Geoderma*、*ESSD*）的端到端学术论文生产与审稿 Skill，兼容 **Antigravity** 与 **OpenAI Codex**。

## 目录结构

```text
nonggong-paper/
├── SKILL.md                                  # 主入口：全局铁律、任务路由、6 步协作流与交付清单
└── references/
    ├── 01-drafting-and-structure.md          # 结构规划、模板对标与初稿起草
    ├── 02-figures-and-maps.md                # 科研统计图、可编辑 PPT 架构图与 ArcGIS Pro 专题图
    ├── 03-word-typesetting.md                # 双栏 Word 排版、防留白、防断表断题与逐页目视核验
    ├── 04-polishing-and-abstract.md          # 去 AI 味润色、四段式核心期刊中英文摘要精修
    └── 05-adversarial-review.md              # 独立审稿角色、逐句分级意见与多轮闭环复审
```

## 快速安装

### 1. 安装到 Antigravity（全局生效）

```bash
git clone https://github.com/qi5667/nonggong-paper-skill.git ~/.gemini/config/skills/nonggong-paper
```

Windows PowerShell：

```powershell
git clone https://github.com/qi5667/nonggong-paper-skill.git "$env:USERPROFILE\.gemini\config\skills\nonggong-paper"
```

### 2. 安装到 OpenAI Codex（全局生效）

```bash
git clone https://github.com/qi5667/nonggong-paper-skill.git ~/.codex/skills/nonggong-paper
```

Windows PowerShell：

```powershell
git clone https://github.com/qi5667/nonggong-paper-skill.git "$env:USERPROFILE\.codex\skills\nonggong-paper"
```

安装后重启 Codex（或开启新会话），即可通过 `$nonggong-paper` 显式调用，或在涉及《农业工程学报》写作、制图、排版与审稿任务时自动触发。

### 3. 仅用于单个项目（工作区级）

将该目录放入项目根目录的 `.agents/skills/nonggong-paper/`（Antigravity 与 Codex 均支持）。

## 后续同步更新

```bash
cd ~/.gemini/config/skills/nonggong-paper && git pull
cd ~/.codex/skills/nonggong-paper && git pull
```
