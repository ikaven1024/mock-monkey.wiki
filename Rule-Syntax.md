# 规则语法

本文档详细介绍 Mock 规则的语法和配置。

## 响应数据格式

### JSON 格式要求

响应数据必须是有效的 **JSON 格式**：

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

**基本类型支持**：

| 类型 | 示例 |
|------|------|
| 对象 | `{"key": "value"}` |
| 数组 | `[1, 2, 3]` |
| 字符串 | `"hello"` |
| 数字 | `123`, `3.14` |
| 布尔值 | `true`, `false` |
| null | `null` |

**嵌套结构支持**：

```json
{
  "code": 0,
  "data": {
    "user": {
      "id": 1,
      "profile": {
        "name": "张三",
        "address": {
          "city": "北京",
          "district": "朝阳区"
        }
      }
    },
    "orders": [
      {"id": 1, "amount": 100},
      {"id": 2, "amount": 200}
    ]
  }
}
```

> **注意**：不支持纯文本或 HTML 响应，必须是有效的 JSON 格式。

### 数组生成语法

使用 Mock.js 的数组语法生成多条数据：

```json
{
  "list|10": [
    {
      "id|+1": 1,
      "name": "张三"
    }
  ]
}
```

**语法说明**：
- `"list|10"` - 生成 10 个元素的数组
- `"id|+1"` - 每次自增 1，从 1 开始

**返回结果**：

```json
{
  "list": [
    {"id": 1, "name": "张三"},
    {"id": 2, "name": "张三"},
    {"id": 3, "name": "张三"},
    // ... 共 10 条
  ]
}
```

**从列表随机选择**：

```json
{
  "status|1": ["active", "inactive", "pending"]
}
```

返回列表中随机一个值：`"active"` 或 `"inactive"` 或 `"pending"`。

## 数据引用方式

响应数据中支持多种引用方式，让数据动态化。

### Mock.js 占位符

MockMonkey 内置了 Mock.js，支持所有 Mock.js 占位符语法。

#### 基本占位符

```json
{
  "id": "@natural(1, 1000)",
  "name": "@cname",
  "englishName": "@name",
  "email": "@email",
  "phone": "@phone",
  "address": "@city(true)",
  "date": "@date",
  "datetime": "@datetime",
  "now": "@now('yyyy-MM-dd HH:mm:ss')",
  "url": "@url",
  "ip": "@ip",
  "color": "@color",
  "rgb": "@rgb",
  "image": "@image('200x100', '#50B347', '#FFF', 'Mock')"
}
```

**返回示例**：

```json
{
  "id": 583,
  "name": "王芳",
  "englishName": "John Smith",
  "email": "t.ue@test.com",
  "phone": "13800138000",
  "address": "北京市 朝阳区",
  "date": "2024-03-22",
  "datetime": "2024-03-22 12:34:56",
  "now": "2024-03-22 12:34:56",
  "url": "http://kvhq.edu/kti",
  "ip": "192.168.0.1",
  "color": "#79f568",
  "rgb": "rgb(128, 200, 86)",
  "image": "https://dummyimage.com/200x100/50B347/FFF&text=Mock"
}
```

#### 常用占位符列表

| 占位符 | 说明 | 示例输出 |
|--------|------|----------|
| `@cname` | 中文姓名 | "张三" |
| `@name` | 英文姓名 | "John Smith" |
| `@first` | 英文名 | "John" |
| `@last` | 英文姓 | "Smith" |
| `@email` | 邮箱 | "example@test.com" |
| `@phone` | 手机号 | "13800138000" |
| `@city` | 城市 | "北京市" |
| `@city(true)` | 城市（含省份） | "北京市 朝阳区" |
| `@province` | 省份 | "北京市" |
| `@county` | 区县 | "朝阳区" |
| `@natural(min, max)` | 自然数 | 42 |
| `@integer(min, max)` | 整数（可负） | -10, 20 |
| `@float(min, max, dmin, dmax)` | 浮点数 | 3.14 |
| `@boolean` | 布尔值 | true/false |
| `@date` | 日期 | "2024-03-22" |
| `@datetime` | 日期时间 | "2024-03-22 12:00:00" |
| `@time` | 时间 | "12:00:00" |
| `@now(format)` | 当前时间 | "2024-03-22 12:00:00" |
| `@url` | URL | "http://..." |
| `@domain` | 域名 | "example.com" |
| `@ip` | IP 地址 | "192.168.0.1" |
| `@color` | 颜色（十六进制） | "#79f568" |
| `@rgb` | 颜色（RGB） | "rgb(128, 200, 86)" |
| `@rgba` | 颜色（RGBA） | "rgba(128, 200, 86, 0.5)" |
| `@image(size, color, text)` | 图片 URL | "https://..." |
| `@ctitle(min, max)` | 中文标题 | "这是一段中文标题" |
| `@cparagraph(min, max)` | 中文段落 | "这是一段中文段落..." |
| `@csentence(min, max)` | 中文句子 | "这是一句中文句子。" |
| `@title(min, max)` | 英文标题 | "Hello World" |
| `@paragraph(min, max)` | 英文段落 | "Lorem ipsum..." |
| `@sentence(min, max)` | 英文句子 | "Hello world." |
| `@word` | 英文单词 | "hello" |
| `@guid` | GUID | "662C5136-7B4F-4E46-A371-ABA69146F627" |
| `@uuid` | UUID | "8a34d577-3c4f-5e8a-9b2c-1d4f6e7a8b9c" |
| `@id` | 身份证号 | "110101199001011234" |

#### 占位符组合

占位符可以嵌套使用：

```json
{
  "user": {
    "name": "@cname",
    "avatar": "@image('100x100', '@color', '#FFF', '@cname')",
    "profile": "@ctitle(10, 30)",
    "website": "@url"
  }
}
```

**返回示例**：

```json
{
  "user": {
    "name": "李明",
    "avatar": "https://dummyimage.com/100x100/79f568/FFF&text=李明",
    "profile": "这是一个随机生成的用户简介标题",
    "website": "http://kvhq.edu/kti"
  }
}
```

### 上下文变量引用

在响应数据中可以引用请求的上下文信息。

#### 可用上下文变量

| 变量 | 说明 | 示例 |
|------|------|------|
| `@ctx.url` | 完整请求 URL | "https://api.example.com/user?id=1" |
| `@ctx.method` | 请求方法 | "GET", "POST", "PUT", "DELETE" |
| `@ctx.body` | 请求体（JSON） | 请求发送的数据 |
| `@ctx.params.xxx` | URL 参数（路径或查询） | 见下文 |

#### 基本引用

```json
{
  "requestUrl": "@ctx.url",
  "requestMethod": "@ctx.method",
  "requestBody": "@ctx.body"
}
```

对于请求 `POST https://api.example.com/users`，请求体为 `{"name": "张三"}`：

**返回结果**：

```json
{
  "requestUrl": "https://api.example.com/users",
  "requestMethod": "POST",
  "requestBody": "{\"name\":\"张三\"}"
}
```

#### URL 参数引用

使用 `@ctx.params.参数名` 引用 URL 中的参数。

**查询参数**（URL 中的 `?page=1&limit=20`）：

```json
{
  "page": "@ctx.params.page",
  "limit": "@ctx.params.limit"
}
```

**路径参数**（URL 中的 `:id`）：

```json
{
  "userId": "@ctx.params.id"
}
```

#### 参数类型转换

默认 `@ctx.params.xxx` 返回字符串，可以使用类型转换语法：

| 语法 | 效果 |
|------|------|
| `@number(ctx.params.id)` | 转换为数字 |
| `@string(ctx.params.id)` | 转换为字符串（默认） |
| `@boolean(ctx.params.id)` | 转换为布尔值 |

```json
{
  "id": "@number(ctx.params.id)",
  "idStr": "@ctx.params.id",
  "isActive": "@boolean(ctx.params.active)"
}
```

#### 参数带后缀引用

当参数值需要拼接后缀时，使用 `@{ctx.params.id}后缀`：

```json
{
  "avatarUrl": "https://cdn.example.com/avatars/@{ctx.params.id}.png",
  "profileLink": "/users/@{ctx.params.id}/profile",
  "fileName": "user_@{ctx.params.id}_data.json"
}
```

> **注意**：如果直接写 `@ctx.params.id.png`，会被解析为 Mock.js 的 `@png` 占位符。因此需要使用 `@{...}` 语法。

### 自定义方法引用

如果定义了[自定义方法](Advanced-Usage#自定义方法alpha)，可以在响应中引用。

#### 简单引用

使用 `@方法名` 引用方法返回值：

```javascript
// 在控制台定义方法
mockMonkey.methods.add('getTimestamp', 'return Date.now();');
```

```json
{
  "timestamp": "@getTimestamp"
}
```

**返回结果**：

```json
{
  "timestamp": 1711084800000
}
```

#### 对象嵌入

使用 `@{...方法名}` 将方法返回的对象嵌入到响应中：

```javascript
// 定义返回对象的方法
mockMonkey.methods.add('getUser', `
  return {
    id: 1,
    name: 'Alice',
    email: 'alice@example.com'
  };
`);
```

```json
{
  "code": 200,
  "user": "@{...getUser}"
}
```

**返回结果**：

```json
{
  "code": 200,
  "user": {
    "id": 1,
    "name": "Alice",
    "email": "alice@example.com"
  }
}
```

#### 对象展开

使用 `@{...方法名}` 作为对象键时，方法返回的对象会展开合并：

```javascript
mockMonkey.methods.add('getBaseResponse', `
  return {
    status: 'success',
    code: 0,
    message: 'OK'
  };
`);
```

```json
{
  "@{...getBaseResponse}": true,
  "data": {
    "items": [1, 2, 3]
  }
}
```

**返回结果**：

```json
{
  "status": "success",
  "code": 0,
  "message": "OK",
  "data": {
    "items": [1, 2, 3]
  }
}
```

## URL 匹配语法

### 字符串匹配（精确匹配）

使用完整的 URL 字符串进行精确匹配：

```
https://api.example.com/user/info
```

只有完全相同的 URL 才会被拦截。

### 带参数 URL 匹配（推荐）

使用 `:参数名` 语法的动态 URL 匹配，配合 `@ctx.params` 引用：

```
https://api.example.com/user/:id
```

**可以匹配**：
- `https://api.example.com/user/123`
- `https://api.example.com/user/456`
- `https://api.example.com/user/abc`

在响应中引用：

```json
{
  "userId": "@ctx.params.id",
  "name": "User @ctx.params.id"
}
```

### 路径参数 + 查询参数

可以同时使用路径参数和查询参数：

**规则 URL**：

```
https://api.example.com/users/:id
```

**响应数据**：

```json
{
  "userId": "@number(ctx.params.id)",
  "page": "@number(ctx.params.page)"
}
```

对于请求 `GET /api/users/123?page=2`，返回：

```json
{
  "userId": 123,
  "page": 2
}
```

> **注意**：当路径参数和查询参数名称相同时，**查询参数优先**。

### 多路径参数

```
https://api.example.com/api/:version/users/:userId/orders/:orderId
```

**响应数据**：

```json
{
  "version": "@ctx.params.version",
  "userId": "@number(ctx.params.userId)",
  "orderId": "@number(ctx.params.orderId)"
}
```

### 正则表达式匹配（已弃用）

> ⚠️ **已弃用**：请使用带参数 URL 代替。

```
/https:\/\/api\.example\.com\/user\/\d+/i
```

## 高级选项

展开"高级选项"可以配置：

### 响应延迟

| 场景 | 延迟时间 |
|------|----------|
| 本地环境 | 0 - 100ms |
| 快速网络 | 100 - 300ms |
| 普通 4G | 300 - 800ms |
| 慢速网络 | 1000 - 3000ms |
| 超时测试 | 30000ms 以上 |

### HTTP 状态码

| 状态码 | 说明 | 使用场景 |
|--------|------|----------|
| 200 | 成功 | 正常响应 |
| 401 | 未授权 | 未登录或 token 过期 |
| 403 | 禁止访问 | 无权限 |
| 404 | 未找到 | 资源不存在 |
| 500 | 服务器错误 | 后端异常 |

## 完整示例

### 用户列表接口

**URL**：

```
https://api.example.com/users
```

**响应数据**：

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "total|10": 100,
    "list|10": [{
      "id|+1": 1,
      "name": "@cname",
      "email": "@email",
      "phone": "@phone",
      "avatar": "@image('100x100', '#50B347', '#fff', '@cname')",
      "status|1": [0, 1],
      "createTime": "@datetime('yyyy-MM-dd HH:mm:ss')"
    }]
  }
}
```

### 用户详情接口

**URL**：

```
https://api.example.com/users/:id
```

**响应数据**：

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "id": "@number(ctx.params.id)",
    "name": "@cname",
    "email": "@email",
    "profile": {
      "bio": "@ctitle(10, 50)",
      "location": "@city(true)",
      "website": "@url"
    },
    "avatar": "https://cdn.example.com/avatars/@{ctx.params.id}.png",
    "isCurrentUser": "@boolean(ctx.params.isMe)"
  }
}
```

### 分页接口

**URL**：

```
https://api.example.com/posts/:category
```

**响应数据**：

```json
{
  "code": 0,
  "message": "success",
  "data": {
    "category": "@ctx.params.category",
    "page": "@number(ctx.params.page)",
    "pageSize": "@number(ctx.params.pageSize)",
    "total": 100,
    "items|10": [{
      "id|+1": 1,
      "title": "@ctitle(10, 30)",
      "summary": "@ctitle(50, 100)",
      "author": "@cname",
      "publishTime": "@datetime('yyyy-MM-dd HH:mm:ss')",
      "views|1": [100, 500, 1000, 5000],
      "likes|1": [10, 50, 100, 500]
    }]
  }
}
```

## 下一步

- [高级用法](Advanced-Usage) - 自定义方法、组合技巧
- [导入导出](Import-Export) - 规则备份与迁移
- [全局 API](Global-API) - 控制台 API 参考

> **提示**：Mock.js 占位符完整语法请参考 [Mock.js 官方文档](https://github.com/nuysoft/Mock)。
