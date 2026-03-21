# 快速开始

本指南将帮助你在 5 分钟内掌握 MockMonkey 的基本使用方法。

## 第一个 Mock 规则

让我们从最简单的场景开始：拦截一个 API 请求并返回模拟数据。

### 场景示例

假设你的应用会请求 `https://api.example.com/user/info` 获取用户信息，现在你想模拟这个接口。

### 操作步骤

#### 1. 打开管理面板

点击页面右下角的悬浮按钮，打开 MockMonkey 面板。

<!-- TODO: 添加悬浮按钮截图 -->

#### 2. 添加规则

切换到"添加"标签页，填写以下信息：

- **URL**: `https://api.example.com/user/info`
- **响应数据**:
```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": 1,
    "name": "张三",
    "email": "zhangsan@example.com"
  }
}
```

<!-- TODO: 添加添加规则表单截图 -->

#### 3. 保存规则

点击"保存"按钮，规则立即生效。

#### 4. 测试验证

现在当你的应用请求 `https://api.example.com/user/info` 时，会返回你设置的模拟数据。

你可以在"网络"标签页中查看请求记录，确认已被拦截。

<!-- TODO: 添加网络请求记录截图 -->

## 基础概念

### URL 匹配规则

MockMonkey 支持以下 URL 匹配方式：

1. **精确匹配**: 完全相同的 URL 才会匹配
   ```
   https://api.example.com/user/info
   ```

2. **带参数 URL 匹配**（推荐）: 使用 `:参数名` 语法匹配动态部分
   ```
   https://api.example.com/user/:id
   ```

   在响应中可以使用 `@ctx.params.参数名` 引用：
   ```json
   {
     "userId": "@ctx.params.id",
     "name": "User @ctx.params.id"
   }
   ```

3. **正则匹配**（已弃用）: 使用正则表达式匹配
   > ⚠️ **不推荐**：正则匹配已弃用，请使用带参数 URL 代替。

### 规则状态

- ✅ **启用**: 规则生效，会拦截匹配的请求
- ❌ **禁用**: 规则不生效，请求正常发送

## 快速操作

### 启用/禁用规则

在"规则"标签页中，点击规则左侧的开关按钮即可切换启用状态。

### 编辑规则

点击规则项右侧的"编辑"按钮，会跳转到"添加"标签页并加载该规则的配置。

### 删除规则

点击规则项右侧的"删除"按钮，确认后即可删除。

## 从网络请求创建规则

如果你看到某个请求想 Mock，可以快速创建规则：

1. 在"网络"标签页找到目标请求
2. 点击该请求右侧的"Mock"按钮
3. 系统会自动填充 URL 和响应数据
4. 根据需要修改后保存

<!-- TODO: 添加从网络请求创建规则的截图 -->

## 使用 Mock.js 占位符

MockMonkey 内置了 Mock.js，你可以使用占位符生成随机数据：

```json
{
  "code": 0,
  "data": {
    "id|+1": 1,
    "name": "@name",
    "email": "@email",
    "phone": "@phone",
    "address": "@city(true)",
    "createTime": "@datetime"
  }
}
```

常用占位符：

| 占位符 | 说明 | 示例 |
|--------|------|------|
| `@name` | 随机姓名 | "张三" |
| `@email` | 随机邮箱 | "abc@example.com" |
| `@phone` | 随机手机号 | "13800138000" |
| `@city` | 随机城市 | "北京市" |
| `@date` | 随机日期 | "2025-01-01" |
| `@datetime` | 随机日期时间 | "2025-01-01 12:00:00" |
| `@boolean` | 随机布尔值 | true/false |
| `@natural` | 随机自然数 | 123 |

> **提示**：更多占位符语法请参考 [Mock.js 官方文档](https://github.com/nuysoft/Mock)。

## 控制台 API

你也可以在浏览器控制台中使用 `mockMonkey` 全局对象：

```javascript
// 添加规则
mockMonkey.add('/api/user', { name: 'Mock User' });

// 列出所有规则
console.log(mockMonkey.list());

// 删除规则
mockMonkey.remove('/api/user');

// 清空所有规则
mockMonkey.clear();
```

完整 API 请查看 [全局 API 参考](Global-API)。

## 下一步

恭喜你已经完成了快速上手！建议按以下顺序继续学习：

1. [基础用法](Basic-Usage) - 学习规则的增删改查等基本操作
2. [规则语法](Rule-Syntax) - 掌握 URL 匹配和响应数据格式
3. [高级用法](Advanced-Usage) - 了解自定义方法等高级功能

## 常见问题

### Q: 规则保存后刷新页面会丢失吗？

A: 不会。所有规则都保存在 localStorage 中，刷新页面、关闭浏览器后都会保留。

### Q: 如何匹配动态 URL？

A: 使用带参数 URL 匹配，例如 `https://api.example.com/user/:id` 可以匹配 `/user/123`、`/user/456` 等，并在响应中通过 `@ctx.params.id` 引用该参数值。

### Q: 可以同时启用多条规则吗？

A: 可以。MockMonkey 会按照添加顺序匹配，使用第一个匹配到的规则。
