# CSDN Rewrite Skills

一套用于 Codex 的 CSDN 技术文章改写流水线 skill。它把单篇技术文章改写成 CSDN 风格 Markdown，并在改写后进行合规与逻辑审查。

## 包含的 skills

- `all-rewrite`：总流水线入口。读取单篇文章，调用改写、图表和审查流程，输出终稿与审查报告。
- `csdn-rewrite`：将技术文章改写为 CSDN 风格中文技术博客，重构标题、叙事、结构和表达。
- `csdn-review`：审查违禁词、敏感表述、引流内容、版权风险和逻辑漏洞，并自动修正可确定问题。
- `drawio`：生成可编辑的 `.drawio` 图表，并按需导出 SVG、PNG 或 PDF。

## 安装

把本仓库中的四个 skill 目录复制到 Codex 可发现的本地 skills 目录。

Windows 示例：

```powershell
git clone https://github.com/15905934729/csdn-rewrite.git
Copy-Item -Recurse -Force .\csdn-rewrite\all-rewrite,.\csdn-rewrite\csdn-rewrite,.\csdn-rewrite\csdn-review,.\csdn-rewrite\drawio C:\Users\<YourUser>\.agents\skills
```

如果你的 Codex 使用 `~/.codex/skills` 作为本地 skill 目录，也可以复制到：

```powershell
Copy-Item -Recurse -Force .\csdn-rewrite\all-rewrite,.\csdn-rewrite\csdn-rewrite,.\csdn-rewrite\csdn-review,.\csdn-rewrite\drawio C:\Users\<YourUser>\.codex\skills
```

安装后重启 Codex 会话，或开启一个新会话，让 Codex 重新加载 skill 列表。

## 使用方式

这套 skill 面向单篇文章流水线处理。推荐直接调用总入口：

```text
Use $all-rewrite to rewrite C:\path\to\article.md
```

中文调用也可以：

```text
使用 $all-rewrite 改写 C:\path\to\article.md，输出 CSDN 终稿和审查报告
```

支持输入：

- `.md`
- `.doc`
- `.docx`

目录批处理不是默认能力。如果需要批量处理，请在提示词里明确说明批量规则。

## 流水线

`$all-rewrite` 会串行执行：

1. 调用 `$csdn-rewrite` 读取原文并改写为 CSDN 风格。
2. 在需要图表时判断图表复杂度：
   - 简单图：直接内联 Mermaid 代码块。
   - 复杂图：调用 `$drawio` 生成 `.drawio` 和导出图表。
3. 调用 `$csdn-review` 审查改写稿，修正风险表述和逻辑问题。
4. 输出终稿、审查报告和图表资源。

## 输出结构

默认输出到原文同级目录：

```text
<原文件目录>/
├── <原文件名>-csdn.md
├── <原文件名>-csdn-review.md
└── diagrams/
    ├── <原文件名>-diagram-01.drawio
    ├── <原文件名>-diagram-01.svg
    └── ...
```

简单图表会以 Mermaid 代码块内联在 Markdown 中，不单独生成文件。

## 改写风格

`csdn-rewrite` 会执行：

- 提取原文技术主干，去掉空泛修饰。
- 用更适合 CSDN 的标题、摘要、H2/H3 层级和短段落重构文章。
- 加入严肃、冷静、实事求是的技术表达。
- 保留代码和技术细节，必要时补充上下文。
- 优先适配 Java、AI、Spring AI、LangChain4j、2026 届实习/校招等技术语境。

## 审查规则

`csdn-review` 会检查：

- 绝对化表述，例如“最好”“永远”“100% 安全”。
- 引流或广告内容，例如关注公众号、加微信等。
- 未注明来源的性能数据、代码片段或大段引用。
- 技术逻辑不一致、步骤跳跃、概念未定义、前后矛盾。

能确定的问题会直接修正；不确定的问题会用 Markdown 注释标记为待确认。

## 注意事项

- `$all-rewrite` 是单篇文章入口，不是目录批处理入口。
- 如果 draw.io CLI 不可用，复杂图表会保留 `.drawio` 文件或降级为 Mermaid。
- `.doc` 和 `.docx` 的文本提取依赖当前环境可用工具；失败时建议先转换为 Markdown。
- 最终发布前仍建议人工检查代码可运行性、数据来源和图片版权。
