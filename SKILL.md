---
name: nonggong-paper
description: >-
  农工paper：面向《农业工程学报》（Transactions of the CSAE）及地学/农科国际期刊
  （如 Geoderma、ESSD）的端到端学术论文写作、科研图表与地图设计、双栏 Word 排版、
  去 AI 味润色及逐句对抗式审稿闭环技能。End-to-end academic manuscript writing,
  figure/map design, double-column Word typesetting, de-AI scholarly polishing,
  and adversarial peer-review workflow for Transactions of the CSAE (《农业工程学报》)
  and geoscience/agricultural journals. Use when drafting a research paper from
  experiments/code, designing or refining scientific figures, architecture
  diagrams, or ArcGIS Pro maps, formatting double-column Word manuscripts
  without blank voids, polishing manuscript prose and abstracts to remove AI
  style, or conducting strict sentence-by-sentence peer review and revision loops.
---

# 农工paper — 《农业工程学报》及地学农科论文全流程技能 (`nonggong-paper`)

本技能将理工农科与地学/遥感/机器学习交叉论文的完整打磨流程封装为模块化工作流，覆盖**初稿起草、图表与地图制作、Word 双栏排版、去 AI 化润色、摘要精修与独立审稿闭环**。

执行任何阶段前，先遵守下方**全局铁律**，再按任务类型**按需读取** `references/` 中对应的专项手册（避免一次性加载无关细节）。

---

## 一、全局铁律（全流程强制生效）

1. **证据溯源优先于行文流畅**
   - 论文中的每个数值、变量名、公式、空间边界与文献结论，均须可追溯至**原始代码、结果表、标准原文或文献全文**。
   - 严禁凭字段缩写臆造中文名称（如必须查脚本公式再命名指数）；严禁未核查国标/区划名录就声称边界“严格依据某国标”；严禁编造或推测未核实的参考文献。
   - 尚未完成的实验或图件，严禁提前写入结果与结论，须显式标记待补位置。
2. **数据冲突裁决与只读保护**
   - 若论文内部表、图、正文、摘要之间数值不一致，先列出冲突点请用户裁决，再全局统一；若用户已明确审核过某表/图，以已审定版本为唯一基准。
   - 严禁擅自改动用户已定稿的区域（例如已手调完毕的前置刊物信息、摘要格式或参考文献格式）；大改/润色优先输出新版本（如 `_v1`、`_v2`），不覆盖原稿，除非用户明确要求原地更新。
3. **证据边界与克制归因**
   - **限定适用范围**：仅在独立测试集占优的结果，必须显式限定“在独立测试集上”；指标持平时不得笼统表述为“均优于”。
   - **不混用统计口径**：明确区分误差幅度（RMSE/MAE）、样本排序（Spearman 相关系数）与预测离散幅度（标准差比）；明确标注审计统计量的分母与归属对象（如梯度冲突比例属于哪次训练过程，而非对照模型或冲突消除率）。
   - **禁止过度因果化与时间过程化**：SHAP/特征重要性仅表述为“对模型预测的贡献 / 重要性排位 / 关联趋势”，不表述为机理“控制作用”；单年份空间分布图只述静态格局，不用“积累”“演化”等动态过程词；样点统计比例不冒充区域面积比例；外部产品对比仅谈空间一致性，不视作真值。
   - **严格控制变量归因**：多组件同时变化时，收益归于完整预测流程；仅在单因素消融对照下才单独归因于对应模块。
4. **疑问与防御性说明后置**
   - 凡需用户核实的口径差异、方法局限与防御性说明，统一集中置于文末（或独立“研究不足与展望”小节），不穿插打断正文客观紧凑的叙事。
5. **系统盘保护与零残留**
   - 严禁在系统盘（`C:\`）生成临时核验 PDF、渲染预览或临时脚本。排版核验所需的临时 PDF 与辅助脚本一律置于当前工作盘（如 `D:\`），目视核验完成后立即删除。

---

## 二、任务路由与按需加载手册

根据用户当前所处阶段，仅读取对应参考手册并执行其检查项：

| 任务场景 | 应读取的参考手册 | 核心产出与验收标准 |
| :--- | :--- | :--- |
| **1. 结构规划与初稿起草**<br>从代码/实验记录/前作起草论文，整理公式、章节与文献 | [01-drafting-and-structure.md](./references/01-drafting-and-structure.md) | 对标期刊模板与范文；2–3 个核心原生公式；待补项显式标注；杜绝前作口径串台 |
| **2. 科研图表与地图制作**<br>统计图、PPT 模型架构图、ArcGIS Pro 采样/分布图 | [02-figures-and-maps.md](./references/02-figures-and-maps.md) | 600 dpi PNG + 可编辑源工程（`.pptx`/`.aprx`）；先定栏宽再出图；科学连续色带与无遮挡整饰 |
| **3. Word 双栏排版与版面治理**<br>调整单双栏、消大片空白、补齐目录大纲、保护前置区 | [03-word-typesetting.md](./references/03-word-typesetting.md) | 零大面积留白、零断表、零图题分离、零公式截断；工作盘临时 PDF 逐页目视核验后清理 |
| **4. 去 AI 化润色与摘要精修**<br>清除翻译腔/自创词/排比套话，重写核心期刊中英文摘要 | [04-polishing-and-abstract.md](./references/04-polishing-and-abstract.md) | 客观克制紧凑；零自造概念；四段式核心期刊摘要；中英文术语与口径 100% 一致 |
| **5. 独立审稿与多轮闭环修订**<br>逐字逐句挑刺、输出分级意见文档、复审改写稿 | [05-adversarial-review.md](./references/05-adversarial-review.md) | 逐条“位置+原句+问题+建议+分级”；二轮复审专查未解决项与新引入错误，直至优先项清零 |

---

## 三、标准端到端协作工作流

当用户发起完整论文写作或大幅重构时，按以下 6 步推进，每步结束均执行对应验收：

1. **摸底与对标**：读取项目总结/代码/结果文件、目标期刊模板及 2–5 篇同刊近期范文，列出数据结构、待补实验与潜在口径冲突。
2. **骨架与初稿**：按 [01-drafting-and-structure.md](./references/01-drafting-and-structure.md) 确定章节点位、核心公式（≤3 个）与图表清单，生成带真实数据与待补标记的初稿。
3. **图表与地图迭代**：按 [02-figures-and-maps.md](./references/02-figures-and-maps.md) 逐张打磨统计图、可编辑 PPT 架构图及 ArcGIS Pro 专题图，确认单栏/跨栏尺寸后统一导出 600 dpi。
4. **双栏入稿与版面消白**：按 [03-word-typesetting.md](./references/03-word-typesetting.md) 嵌入图表并优化单双栏布局，经工作盘临时 PDF 逐页目视核验至零明显留白、零断表断题。
5. **去 AI 化精修与摘要定稿**：按 [04-polishing-and-abstract.md](./references/04-polishing-and-abstract.md) 通篇清除 AI 痕迹与自创术语，最后定稿四段式中英文摘要（输出新版本如 `_v1`）。
6. **对抗式审稿闭环**：切换至 [05-adversarial-review.md](./references/05-adversarial-review.md) 独立审稿角色，逐句输出分级审稿意见；按意见修订后（如 `_v2`）执行第二轮复审，专查残余问题与改写新错，直至全部优先修改项清零。

---

## 四、交付前最终核验清单

每次修改或交付论文前，必须确认以下 6 项全部通过：

- [ ] **六处一致**：表、图、正文结果、讨论、结论、中英文摘要的关键数值与变量名完全一致。
- [ ] **口径严密**：未出现夸大范围、混用口径、SHAP 因果化、自创无出处术语或过度归因。
- [ ] **文献真实**：新增或修改的参考文献均已核验真实性与格式，正文引用编号连续对应。
- [ ] **版面整洁**：已通过工作盘临时 PDF 逐页检查，无大面积空白、表头跨页、图题分离或公式截断。
- [ ] **保护区域未误改**：用户指定的保留区（如已调好的刊物信息、参考文献格式、原稿文件）完整保留。
- [ ] **工作区洁净**：所有临时验证 PDF、临时脚本已彻底删除，C 盘零临时残留。
