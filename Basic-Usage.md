# 基础用法

本文档详细介绍 Mock 规则的管理操作。

## 规则管理界面

MockMonkey 面板的"规则"标签页显示所有已创建的 Mock 规则。

<!-- TODO: 添加规则列表界面截图 -->

### 规则列表信息

每条规则显示以下信息：

- **状态**: 启用 ✅ / 禁用 ❌
- **URL**: 匹配的 URL 模式（字符串或正则）
- **状态码**: 返回的 HTTP 状态码（默认 200）
- **延迟**: 响应延迟时间（毫秒）
- **响应数据**: 模拟的响应内容（可折叠查看）

## 添加规则

### 基本添加

1. 切换到"添加"标签页
2. 填写以下必填字段：
   - **URL**: 要匹配的请求地址
   - **响应数据**: 返回的模拟数据
3. 点击"保存"

### 编辑现有规则

1. 在"规则"标签页，点击目标规则的"编辑"按钮
2. 自动跳转到"添加"标签页并加载规则配置
3. 修改后点击"保存"

## 规则配置选项

### URL 匹配

**字符串匹配**（精确匹配）：

```
https://api.example.com/user/info
```

只有完全相同的 URL 才会被拦截。

**带参数 URL 匹配**（推荐）：

```
https://api.example.com/user/:id
```

使用 `:参数名` 语法，可以在响应中通过 `@ctx.params.参数名` 引用该参数：

```json
{
  "id": "@number(ctx.params.id)",
  "name": "User @ctx.params.id"
}
```

对于请求 `https://api.example.com/user/123`，会返回：

```json
{
  "id": 123,
  "name": "User 123"
}
```

**类型转换语法**：

| 语法 | 效果 |
|------|------|
| `@number(ctx.params.id)` | 返回数字 |
| `@string(ctx.params.id)` | 返回字符串（默认） |
| `@boolean(ctx.params.id)` | 返回布尔值 |
| `@ctx.params.id` | 返回字符串 |

**查询参数支持**：

MockMonkey 不仅支持路径参数，还自动提取 URL 中的查询参数。两者都通过 `ctx.params` 访问：

```json
{
  "page": "@number(ctx.params.page)",
  "limit": "@number(ctx.params.limit)",
  "filter": "@ctx.params.filter"
}
```

对于请求 `/api/users?page=1&limit=20&filter=active`：
- `ctx.params` = `{ page: "1", limit: "20", filter: "active" }`
- 返回 `{ "page": 1, "limit": 20, "filter": "active" }`

**路径参数 + 查询参数**：

可以同时使用路径参数和查询参数：

```json
{
  "userId": "@number(ctx.params.id)",
  "page": "@number(ctx.params.page)"
}
```

对于请求 `/api/users/123?page=2`：
- `ctx.params` = `{ id: "123", page: "2" }`
- 返回 `{ "userId": 123, "page": 2 }`

> **注意**：当路径参数和查询参数名称相同时，**查询参数优先**。

**正则表达式匹配**（已弃用）：

> ⚠️ **不推荐**：正则匹配已弃用，请使用带参数 URL 代替。

```
/https:\/\/api\.example\.com\/user\/\d+/i
```

可以匹配：
- `https://api.example.com/user/123`
- `https://api.example.com/user/456`

**推荐使用**：
```
https://api.example.com/user/:id
```

### 响应数据格式

**只支持 JSON 格式**：

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": 1,
    "name": "用户"
  }
}
```

> **注意**：响应数据必须是有效的 JSON 格式。不支持纯文本或 HTML 响应。

### 高级选项

展开"高级选项"可以配置：

| 选项 | 说明 | 默认值 |
|------|------|--------|
| **延迟** | 响应延迟时间（毫秒） | 0 |
| **状态码** | HTTP 状态码 | 200 |

**延迟示例**：

设置为 `1000`，响应会延迟 1 秒返回，用于模拟真实网络环境。

**状态码示例**：

- `200` - 成功
- `404` - 未找到
- `500` - 服务器错误
- `401` - 未授权

## 规则操作

### 拖动排序

每个规则左侧有拖动手柄 `⋮⋮`，按住并拖动可以调整规则的顺序。

> **提示**：规则列表的顺序决定了匹配优先级，更具体的规则应该放在前面。

### 启用/禁用规则

点击规则左侧的开关按钮：
- 绿色 ✅ = 启用，会拦截匹配的请求
- 灰色 ❌ = 禁用，请求正常发送

### 删除规则

1. 点击规则右侧的"删除"按钮
2. 在确认对话框中点击"确定"

> **注意**：删除操作不可撤销，请谨慎操作。

### 清空所有规则

在"规则"标签页底部，点击"清空所有规则"按钮可以一次性删除所有规则。

## 规则匹配优先级

当多条规则同时匹配一个请求时：

1. 按照规则列表的顺序从上到下匹配
2. 使用第一条匹配到的规则
3. 后续规则不再执行

> **重要**：可以通过拖动规则来调整匹配优先级。将更具体的规则放在前面，更通用的规则放在后面。

### 示例

假设有以下规则（按顺序）：

1. `/api/user/info` - 精确匹配
2. `/\/api\/user\/.*/` - 正则匹配

对于请求 `https://api.example.com/user/info`：
- 规则 1 会匹配（优先）
- 规则 2 也会匹配但不执行

## URL 匹配技巧

### 精确匹配某个接口

```
https://api.example.com/login
```

### 匹配某个路径下的所有接口

使用带参数 URL：

```
https://api.example.com/api/user/:action
```

可以匹配：
- `https://api.example.com/api/user/info`
- `https://api.example.com/api/user/profile`
- `https://api.example.com/api/user/settings`

### 匹配多层级路径

```
https://api.example.com/api/:category/:id
```

可以匹配：
- `https://api.example.com/api/user/123`
- `https://api.example.com/api/post/456`

## 网络请求监控

切换到"网络"标签页，可以查看所有网络请求：

### 请求列表信息

- **方法**: GET / POST / PUT / DELETE 等
- **URL**: 请求地址
- **状态**: 状态码（200、404、500 等）
- **耗时**: 请求耗时（毫秒）
- **Mock**: 是否被 Mock 拦截

### 请求详情

点击某个请求，可以查看：
- 请求方法
- 请求 URL
- 状态码
- 耗时
- 响应数据（可折叠）

### 从请求创建 Mock 规则

1. 在"网络"标签页找到目标请求
2. 点击右侧的"Mock"按钮
3. 自动跳转到"添加"标签页
4. URL 和响应数据已自动填充
5. 根据需要修改后保存

<!-- TODO: 添加从网络请求创建规则的截图 -->

## 数据持久化

所有 Mock 规则都保存在浏览器的 `localStorage` 中：

- 刷新页面规则不会丢失
- 关闭浏览器规则不会丢失
- 清除浏览器数据会删除所有规则

建议定期使用**导出功能**备份规则。

## 下一步

掌握基础用法后，可以学习：

- [高级用法](Advanced-Usage) - 带参数 URL、延迟、状态码
- [导入导出](Import-Export) - 规则备份与迁移

> **提示**：Mock.js 占位符语法请参考 [Mock.js 官方文档](https://github.com/nuysoft/Mock)。
