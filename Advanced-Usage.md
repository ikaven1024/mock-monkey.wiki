# 高级用法

本文档介绍 MockMonkey 的高级功能和技巧。

## 带参数 URL 匹配（推荐）

使用 `:参数名` 语法可以灵活匹配动态 URL，并在响应中引用参数值。

### 基本语法

在 URL 中使用 `:参数名` 作为占位符：

```
https://api.example.com/user/:id
```

在响应数据中使用 `@params.参数名` 引用：

```json
{
  "userId": "@params.id",
  "name": "User @params.id"
}
```

### 常用模式

#### 匹配动态 ID

**规则 URL**：

```
https://api.example.com/user/:id
```

**响应数据**：

```json
{
  "id": "@params.id",
  "name": "User @params.id",
  "email": "user@params.id@example.com"
}
```

匹配：
- `https://api.example.com/user/123` → 返回 `id: "123"`
- `https://api.example.com/user/456` → 返回 `id: "456"`
- `https://api.example.com/user/abc` → 返回 `id: "abc"`

> **注意**：`:参数名` 会匹配除 `/` 外的任意字符。如果需要限制参数格式（如只匹配数字），请使用正则表达式（已弃用）或在响应中验证参数值。

#### 匹配多个路径参数

**规则 URL**：

```
https://api.example.com/api/:version/user/:action
```

**响应数据**：

```json
{
  "version": "@params.version",
  "action": "@params.action",
  "message": "API @params.version, action: @params.action"
}
```

匹配：
- `https://api.example.com/api/v1/user/info` → `version: "v1", action: "info"`
- `https://api.example.com/api/v2/user/profile` → `version: "v2", action: "profile"`

#### 匹配嵌套路径参数

**规则 URL**：

```
https://api.example.com/posts/:postId/comments/:commentId
```

**响应数据**：

```json
{
  "postId": "@params.postId",
  "commentId": "@params.commentId",
  "content": "Comment @params.commentId on post @params.postId"
}
```

匹配：
- `https://api.example.com/posts/42/comments/7` → `postId: "42", commentId: "7"`

### 响应中引用参数的语法

在响应数据中引用参数时，有两种语法：

**简单引用**：使用 `@params.参数名`

```json
{
  "userId": "@params.id",
  "name": "User @params.id"
}
```

**带后缀引用**：使用 `@{params.id}后缀`

当参数值需要拼接后缀时使用，例如拼接文件扩展名、URL 路径等：

```json
{
  "avatarUrl": "https://cdn.example.com/avatars/@{params.id}.png",
  "profileLink": "/users/@{params.id}/profile",
  "fileName": "user_@{params.id}_data.json"
}
```

对于请求 `https://api.example.com/user/123`，返回：

```json
{
  "avatarUrl": "https://cdn.example.com/avatars/123.png",
  "profileLink": "/users/123/profile",
  "fileName": "user_123_data.json"
}
```

> **注意**：如果直接写 `@params.id.png`，会被解析为 Mock.js 的 `@png` 占位符，而不是拼接后缀。因此需要使用 `@{params.id}` 语法明确参数引用的边界。

### 路径参数 + Mock.js

可以结合 Mock.js 占位符使用，生成更丰富的数据：

```json
{
  "userId": "@params.id",
  "userName": "@cname",
  "userEmail": "@email",
  "avatar": "@image('100x100', '@color', '@cname')",
  "message": "User @params.id profile loaded"
}
```

## 正则表达式匹配（已弃用）

> ⚠️ **已弃用**：正则表达式匹配已不推荐使用，请改用[带参数 URL 匹配](#带参数-url-匹配推荐)。

正则表达式在旧版本中可用，但未来可能会移除。

### 迁移指南

| 正则表达式 | 带参数 URL | 说明 |
|-----------|-----------|------|
| `/\/api\/user\/\d+/` | `https://api.example.com/api/user/:id` | 匹配任意值 |
| `/\/api\/v(\d+)\/user/` | `https://api.example.com/api/v:version/user` | 匹配版本号 |
| `/\/api\/user\/(?<id>\d+)/` | `https://api.example.com/api/user/:id` | 命名参数捕获 |

> **注意**：带参数 URL 匹配的是任意非 `/` 字符。如果需要限制参数格式（如只匹配数字），正则表达式仍然可用（已弃用）。

## 响应延迟配置

模拟真实的网络延迟，测试加载状态和超时处理。

### 设置延迟

1. 展开"高级选项"
2. 在"延迟"字段输入毫秒数
3. 保存规则

### 常用延迟值

| 场景 | 延迟时间 |
|------|----------|
| 本地环境 | 0 - 100ms |
| 快速网络 | 100 - 300ms |
| 普通 4G | 300 - 800ms |
| 慢速网络 | 1000 - 3000ms |
| 超时测试 | 30000ms 以上 |

### 动态延迟

**注意**：延迟需要在"高级选项"中的"延迟"字段配置，不能在响应数据中配置。

如需随机延迟，可在控制台中使用 API 配置：

```javascript
// 设置 100-500ms 之间的随机延迟
const delay = Math.floor(Math.random() * 400) + 100;
mockMonkey.add('/api/user', { name: 'Mock' }, { delay });
```

## 自定义状态码

模拟不同的 HTTP 响应状态。

### 常用状态码

| 状态码 | 说明 | 使用场景 |
|--------|------|----------|
| 200 | 成功 | 正常响应 |
| 201 | 已创建 | POST 创建成功 |
| 204 | 无内容 | DELETE 成功 |
| 400 | 请求错误 | 参数验证失败 |
| 401 | 未授权 | 未登录或 token 过期 |
| 403 | 禁止访问 | 无权限 |
| 404 | 未找到 | 资源不存在 |
| 500 | 服务器错误 | 后端异常 |

### 错误响应示例

**401 未授权**：

```json
{
  "code": 401,
  "message": "请先登录",
  "data": null
}
```

**404 未找到**：

```json
{
  "code": 404,
  "message": "资源不存在",
  "data": null
}
```

**500 服务器错误**：

```json
{
  "code": 500,
  "message": "服务器内部错误",
  "data": null
}
```

## 组合技巧

### 技巧 1：环境切换

创建多条规则，通过启用/禁用切换环境。

**开发环境规则**：
- URL: `https://api.example.com/api/:action`
- 响应: 开发环境 Mock 数据
- 状态: ✅ 启用

**测试环境规则**：
- URL: `https://api.example.com/api/:action`
- 响应: 测试环境 Mock 数据
- 状态: ❌ 禁用

### 技巧 2：分页数据

```json
{
  "code": 0,
  "data": {
    "total": 100,
    "page": 1,
    "pageSize": 10,
    "list|10": [{
      "id|+1": 1,
      "name": "@name",
      "email": "@email"
    }]
  }
}
```

生成 10 条用户数据的分页响应。

### 技巧 3：关联数据

使用 `@params` 模拟数据关联：

**规则 URL**：`https://api.example.com/users/:userId/orders`

**响应数据**：

```json
{
  "userId": "@params.userId",
  "orders|5": [{
    "id|+1": 1,
    "userId": "@params.userId",
    "productName": "@ctitle(5, 15)",
    "price": "@float(10, 1000, 2, 2)",
    "status|1": ["pending", "paid", "shipped"]
  }]
}
```

对于请求 `https://api.example.com/users/42/orders`，返回属于用户 42 的订单列表。

## 性能优化

### 规则数量优化

- 规则按顺序匹配，将常用规则放前面
- 使用带参数 URL 合并相似规则（如 `https://api.example.com/user/:id`）
- 定期清理不再使用的规则

### 响应数据大小

- 避免返回过大的响应数据
- 使用分页接口时，控制单页数据量
- 大数据场景可考虑 Mock.js 的数组语法

## 调试技巧

### 查看匹配日志

在浏览器控制台查看匹配过程：

```javascript
// 查看 MockMonkey 实例
console.log(mockMonkey);

// 查看匹配到的规则
console.log(mockMonkey.manager.findMatch('/api/user'));
```

### 临时禁用所有规则

在控制台执行：

```javascript
mockMonkey.manager.rules.forEach(rule => rule.enabled = false);
```

## 下一步

- [全局 API](Global-API) - 控制台 API 参考

> **提示**：Mock.js 占位符语法请参考 [Mock.js 官方文档](https://github.com/nuysoft/Mock)。
