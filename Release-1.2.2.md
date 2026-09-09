# TeXLeaf 1.2.2

[下载正式版 VSIX 与 SHA-256](https://github.com/zhangxh-math/texleaf/releases/tag/v1.2.2)。下载并校验后，在 VS Code 使用“从 VSIX 安装”，重载窗口并确认扩展详情为 1.2.2。

## 修复

- 文字选区使用当前 VS Code 主题的选区颜色，在活动行和展开的导言区上仍然可见；修复 Issue #1 报告的问题。
- 编辑和滚动后，源码编辑按钮继续指向正确的文档范围。
- quiver 草稿在连续标准/增强模式切换后保留；应用或取消草稿后才能进入源码模式。

## 验证

- 760 项单元测试全部通过，类型检查和生产 bundle 检查通过。
- Linux 原生 VS Code 验证了鼠标选区、源码定位、图形编辑、模式切换、应用与撤销。
- 完整 Extension Host 测试在源码和生产 bundle 完全一致的干净 Linux 副本中通过。此前运行出现过依赖时序的宿主测试失败；测试现已隔离临时 Snippet 并等待编辑器与持久化状态。
- 发布提交的 Windows、macOS、Linux 检查全部通过：[CI 记录](https://github.com/zhangxh-math/texleaf/actions/runs/34389815416)。

[[手册首页|Home]] · [[开发与发布|Development-and-Release]]
