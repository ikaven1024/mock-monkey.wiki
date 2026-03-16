# MockMonkey

> 浏览器端 XHR/Fetch 请求拦截与模拟工具

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Greasy Fork](https://img.shields.io/badge/Greasy%20Fork-Install-green.svg)](https://greasyfork.org/zh-CN/scripts/)

## 简介

MockMonkey 是一款运行在浏览器端的 Tampermonkey 用户脚本，无需后端服务即可拦截和模拟 XHR/Fetch 请求。通过可视化管理面板，你可以轻松管理 Mock 规则、实时查看网络请求，非常适合前端开发、调试和测试。

### 核心特性

- 🚀 **纯浏览器运行** - 无需后端服务，所有逻辑在浏览器沙箱中完成
- 🎯 **智能拦截** - 支持 XHR 和 Fetch 请求拦截
- 📋 **可视化管理** - 直观的面板界面，规则管理一目了然
- 💾 **持久化存储** - 规则保存到 localStorage，刷新不丢失
- 🔄 **导入导出** - 支持规则批量导入导出，方便团队协作
- 🎨 **Mock.js 支持** - 内置 Mock.js，支持占位符语法（如 `@name`、`@email`）
- 📡 **网络监控** - 实时显示所有网络请求记录
- 🔗 **带参数 URL** - 支持 `@id` 语法匹配动态 URL，响应中可用 `@params.id` 引用
- ⚙️ **响应控制** - 可配置延迟、状态码
- 🌍 **国际化** - 支持中英文界面切换

## 快速预览

<!-- TODO: 添加面板截图 -->

### 适用场景

- 📱 **前端开发** - 模拟后端接口，提前开发前端功能
- 🐛 **Bug 调试** - 复现特定接口返回的场景
- 🧪 **功能测试** - 测试各种边界情况和错误处理
- 📊 **数据演示** - 在演示环境中展示特定数据
- 🔧 **接口调试** - 查看实时网络请求，分析问题

## 安装

### 1. 安装 Tampermonkey

首先需要在浏览器中安装 Tampermonkey 扩展：

- [Chrome / Edge](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
- [Firefox](https://addons.mozilla.org/zh-CN/firefox/addon/tampermonkey/)
- [Safari](https://apps.apple.com/cn/app/tampermonkey/id1482490089)

### 2. 安装脚本

- 从 [Greasy Fork](https://greasyfork.org/zh-CN/scripts/) 搜索并安装 MockMonkey
- 或从 [GitHub Releases](../../releases) 下载最新的 `.user.js` 文件

### 3. 开始使用

安装成功后，页面右下角会出现 MockMonkey 的悬浮按钮，点击即可打开管理面板。

## 快速开始

添加第一个 Mock 规则只需三步：

1. **打开面板** - 点击右下角的悬浮按钮
2. **添加规则** - 在"添加"标签页填写 URL 和响应数据
3. **保存生效** - 点击保存，规则立即生效

## 下一步

- [安装指南](Installation) - 详细的安装步骤
- [快速开始](Quick-Start) - 5分钟上手教程
- [基础用法](Basic-Usage) - 规则的增删改查
- [高级用法](Advanced-Usage) - 带参数 URL、延迟、状态码
- [导入导出](Import-Export) - 规则备份与迁移
- [常见问题](FAQ) - 常见问题解答
