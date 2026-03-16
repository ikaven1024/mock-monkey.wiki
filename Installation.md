# 安装指南

## 环境要求

- 浏览器：Chrome / Edge / Firefox / Safari 最新版本
- Tampermonkey 或其他用户脚本管理器（如 Violentmonkey）

## 安装步骤

### 第一步：安装 Tampermonkey

Tampermonkey 是一款流行的用户脚本管理器，支持主流浏览器。

#### Chrome / Edge

1. 访问 [Chrome Web Store](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
2. 点击"添加至 Chrome"按钮
3. 在弹出框中点击"添加扩展程序"
4. 安装完成后，工具栏会出现 Tampermonkey 图标

#### Firefox

1. 访问 [Firefox Add-ons](https://addons.mozilla.org/zh-CN/firefox/addon/tampermonkey/)
2. 点击"添加到 Firefox"按钮
3. 在弹出框中点击"添加"
4. 安装完成后，工具栏会出现 Tampermonkey 图标

#### Safari

1. 从 App Store 下载 [Tampermonkey](https://apps.apple.com/cn/app/tampermonkey/id1482490089)
2. 安装后，在 Safari 偏好设置中启用扩展

### 第二步：安装 MockMonkey 脚本

有两种安装方式：

#### 方式一：从 Greasy Fork 安装（推荐）

1. 访问 [MockMonkey - Greasy Fork](https://greasyfork.org/zh-CN/scripts/569271-mock-monkey)
2. 点击"安装此脚本"按钮
3. 在弹出的 Tampermonkey 安装确认框中点击"安装"

<!-- TODO: 添加 Greasy Fork 安装截图 -->

#### 方式二：从 GitHub 安装

1. 访问 [GitHub Releases](https://github.com/ikaven1024/mock-monkey/releases) 页面
2. 下载最新的 `mock-monkey.user.js` 文件
3. 打开 Tampermonkey 管理面板
4. 点击 "+" 号创建新脚本
5. 将下载的文件内容复制粘贴到编辑器中
6. 按 `Ctrl+S` (Mac: `Cmd+S`) 保存

### 第三步：验证安装

1. 刷新任意网页
2. 查看页面右下角是否出现 MockMonkey 的悬浮按钮
3. 点击按钮，应该能看到管理面板

<img width="687" height="457" alt="image" src="https://github.com/user-attachments/assets/2f7e030f-b74b-4da8-a6b7-5ed403c80546" />

## 更新脚本

### 自动更新

Tampermonkey 默认会自动检查脚本更新，通常无需手动操作。

### 手动更新

1. 打开 Tampermonkey 管理面板
2. 找到 MockMonkey 脚本
3. 点击"检查更新"按钮

或从 Greasy Fork/GitHub 重新安装最新版本。

## 卸载脚本

1. 打开 Tampermonkey 管理面板
2. 找到 MockMonkey 脚本
3. 点击删除图标（垃圾桶）
4. 确认删除

> **注意**：卸载脚本会清除所有已保存的 Mock 规则。如需备份规则，请先使用导出功能。

## 常见问题

### Q: 安装后看不到悬浮按钮？

A: 请检查：
- Tampermonkey 是否已启用
- MockMonkey 脚本是否已启用
- 刷新页面确保脚本已加载
- 检查浏览器控制台是否有错误信息
- 浏览器“管理扩展程序”中打开在“开发者模式”
- 浏览器“管理扩展程序” -> "Tampermonkey" -> "详情"中打开在“允许运行用户脚本”

### Q: 脚本在某个网站不生效？

A: 某些网站可能有严格的安全策略（CSP），限制了脚本运行。这是浏览器的安全机制，暂无法完全解决。

### Q: 可以同时安装多个版本吗？

A: 不建议。多个版本可能会产生冲突，导致功能异常。

### Q: 安装后如何检查版本？

A: 打开 MockMonkey 面板，在"网络"标签页可以看到版本信息。

## 下一步

安装完成后，请查看 [快速开始指南](Quick-Start) 学习如何使用。
