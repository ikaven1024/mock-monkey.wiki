# 高级用法

本文档介绍 MockMonkey 的高级功能和技巧。

## 自定义方法（Alpha）

自定义方法允许你编写 JavaScript 函数来生成动态的 Mock 响应数据。

> ⚠️ **Alpha 功能**：自定义方法正在开发中，API 可能会变更。使用需谨慎，避免在生产环境使用。

### 添加方法

#### 通过页面添加（推荐）

1. 打开 MockMonkey 面板
2. 切换到"方法"标签页
3. 点击"添加方法"按钮
4. 填写表单：
   - **名称**：方法名称（如 `getTimestamp`），在响应中使用 `@getTimestamp` 引用
   - **描述**（可选）：方法的用途说明
   - **代码**：JavaScript 函数体，如 `return Date.now();`
5. 点击"添加"保存

**示例**：

- **名称**：`getTimestamp`
- **代码**：
  ```javascript
  return Date.now();
  ```

- **名称**：`getUser`
- **代码**：
  ```javascript
  return {
    id: 1,
    name: 'Alice',
    email: 'alice@example.com'
  };
  ```

#### 通过控制台添加

```javascript
// 添加返回简单值的方法
mockMonkey.methods.add('getTimestamp', 'return Date.now();');

// 添加返回对象的方法
mockMonkey.methods.add('getUser', 'return { id: 1, name: "Alice" };');

// 添加带描述的方法
mockMonkey.methods.add('getCurrentUser', 'return { id: 1, name: "Alice" };', '获取当前用户信息');
```

### 在响应中使用方法

添加方法后，可以在规则响应中引用：

**通过页面添加规则**：

1. 切换到"添加"标签页
2. 在响应数据中使用 `@方法名` 或 `@{...方法名}`

```json
{
  "timestamp": "@getTimestamp",
  "user": "@{...getUser}"
}
```

**通过控制台添加规则**：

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
mockMonkey.methods.add('getUserProfile', `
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
mockMonkey.methods.add('getBaseResponse', `
  return {
    status: 'success',
    code: 0,
    message: 'OK',
    version: '1.0.0'
  };
`);

// 使用展开语法
mockMonkey.add('/api/data', {
  '@{...getBaseResponse}': true,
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

> **注意**：`@{...functionName}` 语法中的值可以是任意值（`true`、`false`、`1`、`null` 等），代码只检查键是否匹配模式。

### 多个方法展开

可以同时展开多个方法返回的对象：

```javascript
mockMonkey.methods.add('getMetadata', `
  return { timestamp: Date.now(), requestId: 'req-123' };
`);

mockMonkey.methods.add('getData', `
  return { items: [1, 2, 3], total: 3 };
`);

mockMonkey.add('/api/list', {
  '@{...getMetadata}': true,
  '@{...getData}': true
});
```

### 访问请求上下文

自定义方法可以访问请求的上下文信息：

```javascript
// 根据路径参数返回用户信息
mockMonkey.methods.add('userById', `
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
- `ctx.Mock` - Mock.js 实例，用于生成随机数据

### 方法管理

#### 通过页面管理

在"方法"标签页中，每个方法卡片提供以下操作：

| 图标 | 操作 | 说明 |
|------|------|------|
| 📋 | 详情 | 展开/收起查看方法代码 |
| ✏️ | 编辑 | 修改方法名称、描述或代码 |
| 🟢/⚫ | 启用/禁用 | 切换方法的启用状态 |
| 🗑️ | 删除 | 删除方法（需确认） |

**拖拽排序**：按住方法卡片可拖动调整方法顺序。

#### 通过控制台管理

```javascript
// 列出所有方法
mockMonkey.methods.list();

// 删除方法（按名称）
mockMonkey.methods.remove('methodName');

// 清空所有方法
mockMonkey.methods.clear();
```

### 最佳实践

**在方法内部使用 Mock.js**

方法返回的对象**不会**再次被处理，因此不能在返回值中使用 Mock.js 占位符。如需动态数据，请在方法内部使用 Mock.js：

```javascript
// ✅ 正确：使用 ctx.Mock
mockMonkey.methods.add('getRandomUser', `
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
mockMonkey.methods.add('getWrongUser', `
  return {
    id: '@natural(1, 1000)',
    name: '@name'
  };
`);
```

**避免方法间的循环引用**

由于方法返回值不会再次处理，也不支持方法间的嵌套调用：

```javascript
// ❌ 不支持：方法引用其他方法
mockMonkey.methods.add('methodA', `
  return { user: '@methodB' };
`);

// ✅ 正确：直接在方法内处理逻辑
mockMonkey.methods.add('methodA', `
  return {
    user: { id: 1, name: 'Alice' }
  };
`);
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

### 监控新请求

```javascript
// 使用 subscribe 监听请求变化
mockMonkey.recorder.subscribe((requests) => {
  const latest = requests[0];
  if (latest) {
    console.log(`[新请求] ${latest.method} ${latest.url}`);
  }
});

console.log('已开启请求监控');
```

## 下一步

- [规则语法](Rule-Syntax) - URL 匹配、响应数据格式
- [全局 API](Global-API) - 控制台 API 参考

> **提示**：Mock.js 占位符语法请参考 [Mock.js 官方文档](https://github.com/nuysoft/Mock)。
