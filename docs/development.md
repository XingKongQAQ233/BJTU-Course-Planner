# 开发与验证

直接编辑 `index.html`。网页运行无需 Node.js、构建步骤、网络或后端。请保持单文件可双击运行。

## 浏览器回归测试

使用 Node.js 22 或更新版本、Playwright 和本机 Edge。在仓库根目录执行以下命令。

```sh
npm install --no-save --no-package-lock playwright
node tests/browser.cjs
```

已安装 Chrome 时也可以把环境变量 `BROWSER_CHANNEL` 设为 `chrome`。将 `PREVIEW` 设为 `1` 可更新 README 截图。测试使用独立的浏览器上下文和虚构数据。

## 发布前检查

- 用新浏览器上下文打开网页，确认仅有演示数据。
- 验证同节次不同周次可共存，周次重叠会提示冲突。
- 按[示例步骤](import.md)验证课程更新、方案匹配、必修环节和去重。
- 从版本库的 `index.html` 复制离线发布附件。不要使用已经导入校内数据的导出文件。
- 提交前检查差异与截图。示例数据、测试和文档中均不得包含真实个人信息。
