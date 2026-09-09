# TeXLeaf 1.2.3

[下载 VSIX 与 SHA-256](https://github.com/zhangxh-math/texleaf/releases/tag/v1.2.3)。校验后使用 VS Code“从 VSIX 安装”，重载窗口并确认版本为 1.2.3。

## 修复

- Zotero 导出期间若文档、项目文献集合或引用设置变化，停止提交并提示重新选择；保留未保存的文献编辑。
- 片段管理器的查找替换与确认弹窗支持 Tab / Shift+Tab 焦点循环，关闭后恢复触发按钮焦点；无效正则通过状态区域提示并禁用应用。
- quiver 导入保留支持的行列间距与 `cramped`，不能准确保留的值显示转换提示，避免静默丢失。

## 验证

- 768 项单元测试通过，类型检查和生产 bundle 检查通过。
- Linux 隔离 VS Code 验证了弹窗键盘焦点、无效正则状态语义、文献声明在真实导出等待期间变化时的提交保护，以及修改交换图节点后间距与紧凑布局的保留。
- 完整隔离 Extension Host 门禁通过；顺序加载交换图回归覆盖 LF 与 CRLF 源码。

[[手册首页|Home]] · [[开发与发布|Development-and-Release]]
