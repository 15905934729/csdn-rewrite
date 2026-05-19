---
name: all-rewrite
description: 完整的 CSDN 技术文章生成流水线：读取原文，调用 csdn-rewrite 改写为 CSDN 风格，按需生成 Mermaid 或 drawio 图表，再调用 csdn-review 审查违禁词、敏感表述和逻辑漏洞，最后输出可发布终稿与审查报告。Use when the user asks to convert a technical article into a CSDN-ready post, run the full rewrite/review pipeline, or explicitly invokes $all-rewrite.
---

# CSDN 文章全流程生成 Skill

一键完成从原始文章到 CSDN 发布就绪稿件的全部流程。

## 输入要求

用户提供一个文件路径，支持格式：
- `.md` — 直接读取 Markdown 内容
- `.doc` / `.docx` — 通过工具提取文本内容

## 执行流程

### 阶段一：内容改写（调用 csdn-rewrite）

读取本地 Codex skill [`csdn-rewrite`](../csdn-rewrite/SKILL.md) 中的完整指令，按其规则执行：

1. 读取原始文章内容
2. 按 CSDN 风格改写（标题、结构、排版、中英文混排规范）
3. 识别适合图表表达的内容，按决策树选择方案：
   - 简单图（≤10 节点）→ 直接写 Mermaid 代码块内联
   - 复杂图（>10 节点或需专业图标）→ 调用 drawio skill 生成 `.drawio` + 导出 `.svg`
4. 图表文件统一存放于 `diagrams/` 子目录
5. 输出改写后文件：`<原文件名>-csdn.md`

参考资料：
- 改写规则详见 [`../csdn-rewrite/SKILL.md`](../csdn-rewrite/SKILL.md)
- CSDN 风格规范详见 [`../csdn-rewrite/references/csdn-style-guide.md`](../csdn-rewrite/references/csdn-style-guide.md)
- 输出示例详见 [`../csdn-rewrite/examples/sample-output.md`](../csdn-rewrite/examples/sample-output.md)

### 阶段二：合规与逻辑审查（调用 csdn-review）

读取本地 Codex skill [`csdn-review`](../csdn-review/SKILL.md) 中的完整指令，对阶段一的产物执行：

1. **违禁词审查**：扫描绝对化用语、引流文案、版权风险、平台违规内容
2. **逻辑漏洞审查**：检查技术逻辑一致性、论述逻辑、结构连贯性
3. **自动修正**：直接修复能确定的问题
4. **标记待确认**：不确定的问题用注释标注

参考资料：
- 审查规则详见 [`../csdn-review/SKILL.md`](../csdn-review/SKILL.md)
- 违禁词清单详见 [`../csdn-review/references/prohibited-words.md`](../csdn-review/references/prohibited-words.md)

### 阶段三：输出终稿

完成审查修正后，最终产物包括：

```
<原文件目录>/
├── <原文件名>-csdn.md              # 终稿（可直接发布）
├── <原文件名>-csdn-review.md       # 审查报告
└── diagrams/                        # 图表目录（如有复杂图表）
    ├── <原文件名>-diagram-01.drawio   # drawio 源文件（可编辑）
    ├── <原文件名>-diagram-01.svg      # 导出 SVG（文档引用）
    └── ...
```

注意：简单图表以 Mermaid 代码块形式内联在文档中，不生成独立文件。

## 执行注意事项

- 阶段一和阶段二**必须串行执行**，阶段二依赖阶段一的输出
- 如果 `$drawio` skill 不可用，复杂图表降级为 Mermaid 代码块或文字描述，并标注 `<!-- [图表降级] drawio 不可用，已用 Mermaid 替代 -->`
- `.doc`/`.docx` 文件使用 `python-docx` 或系统工具提取文本，如果工具不可用则提示用户先转换为 `.md`
- 全流程结束后，向用户报告：
  1. 终稿文件路径
  2. 审查报告摘要（修正了多少问题、待确认多少）
  3. 图表生成情况（Mermaid 内联数量 + drawio 文件数量）

## 输出质量标准

终稿必须满足：
- [ ] 标题含核心技术关键词，15-30 字
- [ ] 结构清晰，H2/H3 层次分明
- [ ] 中英文混排有空格
- [ ] 无绝对化用语
- [ ] 无引流/广告内容
- [ ] 代码块标注语言且可运行
- [ ] 逻辑连贯，无跳步或矛盾
- [ ] 商标/专有名词书写正确
- [ ] 图表引用路径正确（`./diagrams/xxx.svg` 或 Mermaid 代码块）
