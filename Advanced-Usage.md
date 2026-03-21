# 高级用法

本文档介绍 MockMonkey 的高级功能和技巧。

## 带参数 URL 匹配（推荐）

使用 `:参数名` 语法可以灵活匹配动态 URL，并在响应中引用参数值。

### 基本语法

在 URL 中使用 `:参数名` 作为占位符：

```
https://api.example.com/user/:id
```

在响应数据中使用 `@ctx.params.参数名` 引用：

```json
{
  "userId": "@ctx.params.id",
  "name": "User @ctx.params.id"
}
```

### 类型转换

默认情况下，`@ctx.params.xxx` 返回字符串。如需其他类型，使用类型转换语法：

| 语法 | 效果 |
|------|------|
| `@number(ctx.params.id)` | 转换为数字 |
| `@string(ctx.params.id)` | 转换为字符串（默认） |
| `@boolean(ctx.params.id)` | 转换为布尔值 |

```json
{
  "id": "@number(ctx.params.id)",        // 返回数字：123
  "idStr": "@ctx.params.id",             // 返回字符串："123"
  "flag": "@boolean(ctx.params.id)"      // "1"/"true"/"yes" → true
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
  "id": "@number(ctx.params.id)",
  "name": "User @ctx.params.id",
  "email": "user@ctx.params.id@example.com"
}
```

匹配：
- `https://api.example.com/user/123` → 返回 `id: 123`（数字）
- `https://api.example.com/user/456` → 返回 `id: 456`（数字）
- `https://api.example.com/user/abc` → 返回 `id: 0`（@number 转换失败时为 0）

> **注意**：`:参数名` 会匹配除 `/` 外的任意字符。如果需要限制参数格式（如只匹配数字），请使用正则表达式（已弃用）或在响应中验证参数值。

#### 匹配多个路径参数

**规则 URL**：

```
https://api.example.com/api/:version/user/:action
```

**响应数据**：

```json
{
  "version": "@ctx.params.version",
  "action": "@ctx.params.action",
  "message": "API @ctx.params.version, action: @ctx.params.action"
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
  "postId": "@number(ctx.params.postId)",
  "commentId": "@number(ctx.params.commentId)",
  "content": "Comment @ctx.params.commentId on post @ctx.params.postId"
}
```

匹配：
- `https://api.example.com/posts/42/comments/7` → `postId: "42", commentId: "7"`

### 响应中引用参数的语法

在响应数据中引用参数时，有以下语法：

**简单引用**：使用 `@ctx.params.参数名`（返回字符串）

```json
{
  "userId": "@ctx.params.id",
  "name": "User @ctx.params.id"
}
```

**类型转换引用**：使用 `@number(...)`、`@string(...)`、`@boolean(...)`

```json
{
  "id": "@number(ctx.params.id)",        // 数字：123
  "idStr": "@string(ctx.params.id)",     // 字符串："123"
  "isActive": "@boolean(ctx.params.id)"  // 布尔：true/false
}
```

**带后缀引用**：使用 `@{ctx.params.id}后缀`

当参数值需要拼接后缀时使用，例如拼接文件扩展名、URL 路径等：

```json
{
  "avatarUrl": "https://cdn.example.com/avatars/@{ctx.params.id}.png",
  "profileLink": "/users/@{ctx.params.id}/profile",
  "fileName": "user_@{ctx.params.id}_data.json"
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

> **注意**：如果直接写 `@ctx.params.id.png`，会被解析为 Mock.js 的 `@png` 占位符，而不是拼接后缀。因此需要使用 `@{ctx.params.id}` 语法明确参数引用的边界。

### 路径参数 + Mock.js

可以结合 Mock.js 占位符使用，生成更丰富的数据：

```json
{
  "userId": "@number(ctx.params.id)",
  "userName": "@cname",
  "userEmail": "@email",
  "avatar": "@image('100x100', '@color', '@cname')",
  "message": "User @ctx.params.id profile loaded"
}
```

## 路径参数与查询参数

MockMonkey 同时支持从 URL 中提取**路径参数**和**查询参数**，两者都会合并到 `ctx.params` 对象中。

### 参数合并规则

当 URL 同时包含路径参数和查询参数时：

**规则 URL**：

```
https://api.example.com/users/:id
```

**响应数据**：

```json
{
  "userId": "@number(ctx.params.id)",
  "page": "@number(ctx.params.page)",
  "pageSize": "@number(ctx.params.pageSize)",
  "message": "User @ctx.params.id on page @ctx.params.page"
}
```

**请求示例**：

```
GET /api/users/123?page=2&pageSize=10
```

**ctx.params 内容**：

```javascript
{
  id: "123",
  page: "2",
  pageSize: "10"
}
```

**返回结果**：

```json
{
  "userId": 123,
  "page": 2,
  "pageSize": 10,
  "message": "User 123 on page 2"
}
```

### 仅使用查询参数

即使规则 URL 没有定义路径参数，也可以使用查询参数：

**规则 URL**：

```
https://api.example.com/users
```

**响应数据**：

```json
{
  "page": "@number(ctx.params.page)",
  "limit": "@number(ctx.params.limit)",
  "filter": "@ctx.params.filter"
}
```

**请求示例**：

```
GET /api/users?page=1&limit=20&filter=active
```

**返回结果**：

```json
{
  "page": 1,
  "limit": 20,
  "filter": "active"
}
```

### 参数优先级

当路径参数和查询参数具有**相同名称**时，**查询参数优先**：

**规则 URL**：

```
https://api.example.com/items/:id
```

**响应数据**：

```json
{
  "itemId": "@ctx.params.id"
}
```

**请求示例**：

```
GET /api/items/123?id=999
```

**ctx.params 内容**：

```javascript
{
  id: "999"  // 查询参数覆盖路径参数
}
```

**返回结果**：

```json
{
  "itemId": "999"
}
```

> **提示**：这个特性可以用于测试，通过查询参数临时覆盖路径参数的值。

### 复杂查询参数示例

**规则 URL**：

```
https://api.example.com/posts/:postId/comments
```

**响应数据**：

```json
{
  "postId": "@number(ctx.params.postId)",
  "page": "@number(ctx.params.page)",
  "limit": "@number(ctx.params.limit)",
  "sort": "@ctx.params.sort",
  "comments|10": [
    {
      "id|+1": 1,
      "postId": "@number(ctx.params.postId)",
      "content": "@ctitle(10, 50)"
    }
  ]
}
```

**请求示例**：

```
GET /api/posts/42/comments?page=1&limit=10&sort=latest
```

**返回结果**：

```json
{
  "postId": 42,
  "page": 1,
  "limit": 10,
  "sort": "latest",
  "comments": [
    { "id": 1, "postId": 42, "content": "..." },
    { "id": 2, "postId": 42, "content": "..." },
    // ... 更多评论
  ]
}
```

### 查询参数验证

虽然 MockMonkey 会自动提取查询参数，但参数值始终是**字符串类型**。使用类型转换语法来获取正确的类型：

```json
{
  "page": "@number(ctx.params.page)",
  "enabled": "@boolean(ctx.params.enabled)"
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

使用 `@ctx.params` 模拟数据关联：

**规则 URL**：`https://api.example.com/users/:userId/orders`

**响应数据**：

```json
{
  "userId": "@ctx.params.userId",
  "orders|5": [{
    "id|+1": 1,
    "userId": "@ctx.params.userId",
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

## 自定义方法（Alpha）

自定义方法允许你编写 JavaScript 函数来生成动态的 Mock 响应数据。

### 基本语法

**通过控制台添加方法**：

```javascript
// 添加返回简单值的方法
mockMonkey.addMethod('getTimestamp', 'return Date.now();');

// 添加返回对象的方法
mockMonkey.addMethod('getUser', 'return { id: 1, name: "Alice" };');
```

**在响应中使用方法**：

```javascript
// 方式 1：简单引用 @functionName
mockMonkey.add('/api/time', { timestamp: '@getTimestamp' });

// 方式 2：对象嵌入 @{...functionName}
mockMonkey.add('/api/user', { user: '@{...getUser}' });
```

### 对象嵌入语法

使用 `@{...functionName}` 将方法返回的对象嵌入到响应中：

```javascript
// 定义返回对象的方法
mockMonkey.addMethod('getUserProfile', `
  return {
    id: 1,
    name: 'Alice',
    email: 'alice@example.com',
    avatar: 'https://example.com/avatar.png'
  };
`);

// 在响应中嵌入
mockMonkey.add('/api/profile', {
  code: 200,
  user: '@{...getUserProfile}',
  timestamp: 123456
});
```

**返回结果**：

```json
{
  "code": 200,
  "user": {
    "id": 1,
    "name": "Alice",
    "email": "alice@example.com",
    "avatar": "https://example.com/avatar.png"
  },
  "timestamp": 123456
}
```

### 对象展开语法

使用 `@{...functionName}` 作为对象键时，方法返回的对象会展开合并到当前对象中：

```javascript
// 定义基础响应方法
mockMonkey.addMethod('getBaseResponse', `
  return {
    status: 'success',
    code: 0,
    message: 'OK',
    version: '1.0.0'
  };
`);

// 使用展开语法
mockMonkey.add('/api/data', {
  '@{...getBaseResponse}': true,  // `true` 只是占位符，可以是任意值
  data: {
    items: [1, 2, 3],
    total: 3
  }
});
```

**返回结果**：

```json
{
  "status": "success",
  "code": 0,
  "message": "OK",
  "version": "1.0.0",
  "data": {
    "items": [1, 2, 3],
    "total": 3
  }
}
```

> **注意**：`@{...functionName}` 语法中的 `true` 只是一个占位符。JSON 要求键必须有值，所以可以使用任意值（`true`、`false`、`1`、`null` 等）——代码只检查键是否匹配模式。

### 多个方法展开

可以同时展开多个方法返回的对象：

```javascript
mockMonkey.addMethod('getMetadata', `
  return { timestamp: Date.now(), requestId: 'req-123' };
`);

mockMonkey.addMethod('getData', `
  return { items: [1, 2, 3], total: 3 };
`);

mockMonkey.add('/api/list', {
  '@{...getMetadata}': true,
  '@{...getData}': true
});
```

**返回结果**：

```json
{
  "timestamp": 1712345678901,
  "requestId": "req-123",
  "items": [1, 2, 3],
  "total": 3
}
```

### 访问请求上下文

自定义方法可以访问请求的上下文信息：

```javascript
// 根据路径参数返回用户信息
mockMonkey.addMethod('userById', `
  const id = ctx.params.id;
  return {
    id: parseInt(id),
    name: 'User ' + id,
    email: 'user' + id + '@example.com'
  };
`);

// 规则 URL: https://api.example.com/users/:id
mockMonkey.add('https://api.example.com/users/:id', {
  code: 200,
  data: '@{...userById}'
});
```

**上下文变量**：
- `ctx.url` - 请求的完整 URL
- `ctx.method` - 请求方法（GET、POST 等）
- `ctx.body` - 请求体
- `ctx.params` - 从 URL 中提取的路径参数
- `ctx.Mock` - Mock.js 实例，用于生成随机数据（包含 `mock` 方法和 `Random` 对象）

### 复杂逻辑示例

**条件返回**：

```javascript
mockMonkey.addMethod('conditionalUser', `
  const id = ctx.params.id;
  if (id === '1') {
    return { id: 1, name: 'Admin', role: 'admin' };
  }
  return { id: parseInt(id), name: 'User ' + id, role: 'user' };
`);
```

**数组生成**：

```javascript
mockMonkey.addMethod('generateUsers', `
  const count = parseInt(ctx.params.count) || 10;
  const users = [];
  for (let i = 1; i <= count; i++) {
    users.push({
      id: i,
      name: 'User ' + i,
      email: 'user' + i + '@example.com'
    });
  }
  return { users, total: count };
`);
```

### 最佳实践

**在方法内部使用 Mock.js**

方法返回的对象**不会**再次被处理，因此不能在返回值中使用 Mock.js 占位符或其他方法引用。如需动态数据，请在方法内部使用 Mock.js：

```javascript
// ✅ 正确：使用 ctx.Mock
mockMonkey.addMethod('getRandomUser', `
  return ctx.Mock.mock({
    id: '@natural(1, 1000)',
    name: '@name',
    email: '@email',
    address: {
      city: '@city',
      country: '@country'
    }
  });
`);

// ❌ 错误：返回值中的占位符不会被处理
mockMonkey.addMethod('getWrongUser', `
  return {
    id: '@natural(1, 1000)',  // 不会被处理
    name: '@name'              // 不会被处理
  };
`);
```

**避免方法间的循环引用**

由于方法返回值不会再次处理，也不支持方法间的嵌套调用：

```javascript
// ❌ 不支持：方法引用其他方法
mockMonkey.addMethod('methodA', `
  return { user: '@methodB' };  // methodB 不会被调用
`);

// ✅ 正确：直接在方法内处理逻辑
mockMonkey.addMethod('methodA', `
  // 直接处理或调用其他逻辑
  return {
    user: { id: 1, name: 'Alice' }
  };
`);
```

**返回完整对象**

方法应该返回最终的数据结构，而不是包含占位符的中间数据：

```javascript
// ✅ 正确：返回完整对象
mockMonkey.addMethod('getUserWithAddress', `
  return {
    user: ctx.Mock.mock({ id: '@natural(1, 1000)', name: '@name' }),
    address: ctx.Mock.mock({ city: '@city', country: '@country' })
  };
`);
```

### 方法管理

```javascript
// 列出所有方法
mockMonkey.listMethods();

// 删除方法
mockMonkey.removeMethod('methodName');

// 启用/禁用方法
// 在界面中点击方法卡片的状态图标即可
```

## 下一步

- [全局 API](Global-API) - 控制台 API 参考

> **提示**：Mock.js 占位符语法请参考 [Mock.js 官方文档](https://github.com/nuysoft/Mock)。
