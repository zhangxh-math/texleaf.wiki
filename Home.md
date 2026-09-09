# TeXLeaf 1.2.3 Wiki

TeXLeaf 是面向 VS Code 的可视化 LaTeX 写作扩展。它始终编辑原来的 `.tex` / `.bib`：可视化模式、同标签页源码模式和 VS Code 原生编辑器共享同一份 `TextDocument`、dirty 状态与 Undo/Redo 历史，不生成需要回写的中间文档。

TeXLeaf 不包含 TeX 编译器。编译、PDF 查看、SyncTeX 与编译诊断交给 [LaTeX Workshop](https://github.com/James-Yu/LaTeX-Workshop)；TeXLeaf 专注于可视化写作、Snippet、公式预览、项目引用、Zotero 和可选 AI 正文检查。

当前 TeXLeaf 是 **LaTeX Workshop 桥接版**：TeXLeaf 的兼容桥复用 LaTeX Workshop 已加载的运行时模块、编译配方和执行器；运行时结构不兼容时回退到公开命令及必要的临时原生编辑器上下文。PDF 查看、SyncTeX 和编译诊断继续由 LaTeX Workshop 提供。[**TexLeaf-Z**](https://github.com/zhangxh-math/TexLeaf-Z-Client) 已提供独立的集成编译客户端，可按自己的工作流选择使用。

## 1.2.3 更新

- Zotero 导出期间若文档、项目文献集合或引用设置变化，停止提交并提示重新选择；保留未保存的文献编辑。
- 片段管理器的查找替换与确认弹窗支持 Tab / Shift+Tab 焦点循环，关闭后恢复触发按钮焦点；无效正则通过状态区域提示并禁用应用。
- quiver 导入保留支持的行列间距与 `cramped`，不能准确保留的值显示转换提示，避免静默丢失。

完整说明见 [[1.2.3 版本说明|Release-1.2.3]]；[下载 VSIX 与 SHA-256](https://github.com/zhangxh-math/texleaf/releases/tag/v1.2.3)。

## 此前 1.2.2 更新

修复文字选区显示、编辑和滚动后的源码按钮定位，以及模式切换时的 quiver 草稿保护。完整说明见 [[1.2.2 版本说明|Release-1.2.2]]；从 [v1.2.2 Release](https://github.com/zhangxh-math/texleaf/releases/tag/v1.2.2) 下载 VSIX 与 SHA-256，核对后使用 VS Code“从 VSIX 安装”。

## 此前 1.2.1 更新

本版迁入中文 quiver 1.7.0 实际代码集成、Beamer 样式与分栏正文、alert、IME 取消恢复和表格/插入修复。增强图形使用保留原图颜色的浅色纸面，默认缩放 150%，可设置 50–400%。1.2.0 的标准/增强模式、图形缓存、标题/摘要、文献公式与编号修复继续保留。完整操作与限制见 [[可视化编辑器|Visual-Editor]]，代码来源和 MIT 原许可证见 [[致谢与开发说明|Acknowledgements-and-Development]]。

## 快速开始

1. 安装 VS Code `1.98+`。需要生成 PDF 时，另行安装本机 TeX 发行版和 LaTeX Workshop。
2. 安装 TeXLeaf 后打开一个已经保存的 `.tex` 文件。默认进入可视化编辑器。
3. 点击公式、标题、定理、列表、表格、citation 或 reference chip，原位显示它对应的真实 LaTeX 源码；把光标移到别处后恢复可视化。
4. 工具栏“源码”在同一标签页显示完整高亮源码；“原生”打开 VS Code 原生文本编辑器。
5. 从工具栏运行编译、PDF 或 SyncTeX。项目引用、Zotero 与 AI 功能可以分别启用，不互相强制依赖。

若希望 `.tex` 默认使用源码编辑器，把 `texleaf.visualEditor.defaultMode` 设为 `source`；需要时运行 **TeXLeaf: 使用可视化编辑器打开**，或使用 **Reopen Editor With...**。

从安装准备到公式、Snippet、环境键位、表格、交换图、项目引用、Zotero、AI、编译与排障的连续教程见 [[完整使用手册|User-Guide]]。

## 功能地图

### 可视化 LaTeX 编辑

- 行内、行间、`equation`、`align`、matrix/cases 等数学环境由本地 MathJax 4 Worker 渲染；编辑源码时显示跟随精确光标的 Math Preview。
- 标题、作者、日期、章节、定理、证明、列表、表格、图片和 bibliography 以文档结构显示，同时保留原始源码、注释和空白。
- 点击隐藏的 `\begin{...}` / `\end{...}` 所在逻辑行会成对显示环境边界；上下方向键按 LaTeX 逻辑行移动，多行公式作为一个整体展开。
- 块级环境只使用 `Shift+Enter` 跳出，并保留外层缩进。`Tab` 和普通 `Enter` 不跳出块环境；已完成的行内公式允许 `Tab` 越过结束定界符。
- 中文 IME composition、全角标点、退格和临时拼音经过范围保护，不应吞掉已有公式或括号。
- 长文档只渲染当前可视区附近的重组件；快速滚动停止后最终视口优先补齐。

详见 [[可视化编辑器|Visual-Editor]]。

### Snippet、模板与数学输入

- 当前工厂库包含 **223 条**可编辑 Snippet 和四个整篇 article/Beamer 模板。
- 支持自动/手动/正则/Visual 片段、嵌套 tabstop、结构化管理器、高级 JSONC、导入/导出和 VS Code Settings Sync。
- 常用输入包括 `lm`、`dm`、`//`、`;a`、`\thm`、`\lem`、`\dfn`；`Ctrl+Alt+L`（macOS 为 `Cmd+Alt+L`）打开完整片段选择器。
- 自动分式把 `=`、`<`、`>`、`\le` / `\leq`、`\ge` / `\geq` 等关系符视为分子边界；还支持括号级联放大、Tabout、成对括号和 matrix/align 键位。

详见 [[片段与模板|Snippets-and-Templates]]、[[Snippet 格式|Snippet-Format]]。

### 项目、交叉引用与文献

- TeXLeaf 从显式 root、`% !TEX root`、`documentclass`、`subfiles` 或唯一反向包含关系建立保守项目上下文；动态路径、歧义和越出工作区的目标会 fail closed。
- `\ref` / `\eqref` 支持跨文件补全、预览与跳转。多行公式预览显示整条公式，但只高亮当前 label 对应的那一行；所有带箭头的引用把箭头放在 chip 右侧。
- citation 候选合并当前 bibliography 与 Zotero/Better BibTeX 快照，按 citekey、标题、作者、年份、DOI 和 ISBN 本地检索。
- 悬停 citation 显示完整文献详情；光标离开 cite 源码范围后，源码 chip 与详情卡使用同一生命周期一起收起。

详见 [[文献与 Zotero|References-and-Zotero]]、[[可视化编辑器：项目与引用|Visual-Editor#多文件项目与交叉引用]]。

### AI 写作助手

AI 写作默认关闭，使用用户自己的 DeepSeek Chat Completions 或 OpenAI Responses API Key。它支持自动/手动正文检查、整篇分段检查、改写和行内续写；ChatGPT Plus/Pro 或 Codex 用量不能代替 API 额度。

- 数学、citation、label、URL、注释、代码和未知 TeX 结构先在本地遮罩；公式用不可编辑的等长语义占位符替代，源码不会发送。
- 建议经过严格字段、offset、逐字 `original`、可编辑正文和重叠校验后，发布到 VS Code 原生 **Problems**，source 为 `TeXLeaf AI`。
- 点击 Problems 条目会打开正确物理文档并定位准确行列，同时显示建议卡；灯泡、Hover 和命令可应用或忽略建议。
- 原有检查队列、增量失效、稳定 issue ID、批量确认与本机持久化语义保持不变；TeXLeaf 不再维护独立“文档问题”侧栏。
- LaTeX 编译诊断完全由 LaTeX Workshop 发布到同一个 Problems 面板，TeXLeaf 不复制、不解释编译错误。

详见 [[AI 写作助手|AI-Writing]]。

### Math Preview

原生源码编辑器和可视化公式源码态共用 Math Preview。支持 Cursor、Hover 或两者组合，以及 `autoAbove`、`autoBelow`、固定 `above` / `below`。连续输入采用 last-known-good 更新；临时无效 TeX 不会让卡片每键闪烁。

详见 [[Math Preview|Math-Preview]]。

## 配置概览

TeXLeaf 1.2.2 共有 **61 个**用户设置，分成五组：

1. 片段：22 项；
2. 文献：9 项；
3. AI 写作：14 项；
4. 可视化编辑器：9 项；
5. 预览：7 项。

完整默认值、scope、安全规范化和示例见 [[配置参考|Configuration]]。

## 安全与隐私边界

- 默认片段与公式渲染完全本地运行；未信任工作区不会联网调用 AI、访问 Zotero、创建 bibliography 或加载项目附加片段文件。
- API Key 存在当前扩展环境的 SecretStorage，不写入仓库、`settings.json` 或普通 Settings Sync。
- 本机 AI 问题缓存不保存论文全文；只有完整源码长度与 SHA-256 精确匹配时才尝试恢复，并逐条重新验证。
- bibliography 写入采用版本校验和 WorkspaceEdit；目标冲突、动态路径、重复 key 或文档变化时停止，不猜测覆盖。

## 其他页面

- [[故障排查|Troubleshooting]]
- [[开发与发布|Development-and-Release]]
- [[支持 TeXLeaf|Support-TeXLeaf]]
- [[许可证、署名与再分发|License-and-Attribution]]
- [[致谢与开发说明|Acknowledgements-and-Development]]
