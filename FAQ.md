# 常见问题

本文档收集了 MockMonkey 使用中的常见问题及解决方案。

## 安装相关问题

### Q: 安装后看不到悬浮按钮？

**可能原因**：

1. Tampermonkey 未启用
2. 脚本未启用
3. 页面 CSP 限制
4. 浏览器扩展冲突

**解决方法**：

1. 检查 Tampermonkey 图标是否为彩色（启用状态）
2. 打开 Tampermonkey 管理面板，确认 MockMonkey 脚本已启用
3. 按 F12 打开控制台，查看是否有错误信息
4. 尝试刷新页面或在新标签页中打开

### Q: 脚本在某个网站不生效？

**可能原因**：

- 网站使用了严格的内容安全策略（CSP）
- 网站检测并阻止了脚本注入
- 脚本与网站其他代码冲突

**解决方法**：

- 这是浏览器的安全机制，某些情况下无法完全解决
- 尝试在 Tampermonkey 设置中调整脚本运行顺序
- 检查浏览器控制台的错误信息

### Q: 如何检查脚本是否正在运行？

**方法**：

1. 打开浏览器控制台（F12）
2. 输入 `typeof mockMonkey`，如果返回 `"object"` 则表示脚本已加载

```javascript
console.log(typeof mockMonkey); // 应该输出 "object"
console.log(mockMonkey.version); // 查看版本号
```

## 规则相关问题

### Q: 添加了规则但不生效？

**排查步骤**：

1. **确认规则已启用**
   - 检查规则列表中的状态是否为 ✅

2. **检查 URL 匹配**
   - 确认请求 URL 与规则中的 URL 匹配
   - 如果使用带参数 URL（如 `/api/user/:id`），检查参数名称是否正确

3. **查看网络请求**
   - 切换到"网络"标签页
   - 发起请求后查看是否被拦截
   - 检查请求的 URL 是否与预期一致

4. **检查规则顺序**
   - 如果有多条规则，可能是前面的规则优先匹配了
   - 尝试调整规则顺序

### Q: 如何匹配动态 URL？

**方法**：使用带参数 URL 匹配（推荐）

```
https://api.example.com/user/:id
```

在响应中可以使用 `@ctx.params.id` 引用该参数：

```json
{
  "userId": "@ctx.params.id",
  "name": "User @ctx.params.id"
}
```

> ⚠️ **注意**：正则表达式匹配已弃用，请使用带参数 URL 代替。

### Q: 可以同时启用多条规则吗？

**可以**，但要注意：

- 规则按顺序匹配，使用第一个匹配到的规则
- 建议将更具体的规则放在前面
- 使用带参数 URL 合并相似规则（如 `https://api.example.com/:path*`）

### Q: 如何测试规则是否正确？

**方法**：

1. 在"网络"标签页发起请求
2. 查看请求的"Mock"列是否显示 ✅
3. 点击请求查看响应数据是否为 Mock 数据

## 响应数据相关问题

### Q: Mock.js 占位符不生效？

**可能原因**：

- 占位符语法错误
- 某些占位符不支持

**检查方法**：

```json
{
  "name": "@cname",           // ✅ 正确
  "email": "@email",          // ✅ 正确
  "wrong": "@undefined"       // ❌ 错误，不存在的占位符
}
```

### Q: 如何返回随机数据？

**方法**：使用 Mock.js 的数组语法

```json
{
  "status|1": ["pending", "active", "completed"],
  "code|1": [0, 0, 0, 500]  // 25% 概率返回 500 错误
}
```

### Q: 如何模拟分页数据？

**方法**：

```json
{
  "code": 0,
  "data": {
    "total": 100,
    "page": 1,
    "pageSize": 10,
    "list|10": [{
      "id|+1": 1,
      "name": "@cname"
    }]
  }
}
```

### Q: 响应数据太大怎么办？

**建议**：

- 使用分页接口
- 减少数组长度：`"list|5"` 而不是 `"list|100"`
- 精简返回字段

## 性能相关问题

### Q: 规则太多会影响性能吗？

**影响程度**：轻微

- 规则数量在 100 条以内基本无影响
- 建议定期清理不用的规则
- 使用正则合并相似规则

### Q: 网络请求记录占内存吗？

**是的**，但有限制：

- 最多保存 500 条记录
- 超出后自动删除旧记录
- 可手动点击"清空记录"

### Q: 面板操作卡顿怎么办？

**可能原因**：

- 规则数量过多
- 响应数据过大

**解决方法**：

- 清空不用的规则
- 清空网络请求记录
- 重启浏览器

## 数据持久化相关问题

### Q: 刷新页面规则会丢失吗？

**不会**

- 规则保存在 `localStorage` 中
- 刷新页面、关闭浏览器都不会丢失
- 清除浏览器数据会删除规则

### Q: 如何备份规则？

**方法**：使用导出功能

1. 打开面板 → "添加"标签页
2. 点击"导出规则"
3. 保存到文件或版本控制

### Q: 更换电脑如何迁移规则？

**方法**：

1. 旧电脑：导出规则
2. 新电脑：安装 MockMonkey
3. 导入规则文件

## 高级功能相关问题

### Q: 如何模拟网络延迟？

**方法**：

1. 编辑规则
2. 展开"高级选项"
3. 设置"延迟"为毫秒数（如 1000）

### Q: 如何模拟错误响应？

**方法**：

1. 设置状态码为 400/401/404/500 等
2. 在响应数据中返回错误信息

```json
{
  "code": 500,
  "message": "服务器内部错误",
  "data": null
}
```

### Q: 如何使用路径参数？

**方法**：使用带参数 URL 配合 `@ctx.params.xxx` 语法

规则 URL：`https://api.example.com/api/user/:id`

响应数据：

```json
{
  "userId": "@ctx.params.id",
  "userName": "User @ctx.params.id"
}
```

对于请求 `https://api.example.com/api/user/123`，返回：

```json
{
  "userId": "123",
  "userName": "User 123"
}
```

## 开发相关问题

### Q: 如何在控制台使用 API？

**方法**：

```javascript
// 添加规则
mockMonkey.add('/api/user', { name: 'Mock' });

// 查看所有规则（打印到控制台）
mockMonkey.list();

// 查看请求记录（打印到控制台）
mockMonkey.listRequests();

// 删除规则
mockMonkey.remove('/api/user');

// 清空所有规则
mockMonkey.clear();
```

### Q: 如何调试规则匹配？

**方法**：

```javascript
// 测试 URL 匹配
const match = mockMonkey.manager.findMatch('https://api.example.com/user/info');
console.log(match);
```

### Q: 如何贡献代码？

**步骤**：

1. Fork 项目仓库
2. 创建功能分支
3. 提交 Pull Request

## 其他问题

### Q: 支持 HTTPS 吗？

**支持**

MockMonkey 不区分 HTTP/HTTPS，只要 URL 匹配即可拦截。

### Q: 支持 WebSocket 吗？

**不支持**

MockMonkey 只能拦截 XMLHttpRequest 和 Fetch 请求。

### Q: 支持 GraphQL 吗？

**支持**

GraphQL 通常通过 Fetch 发送，只要 URL 匹配即可拦截。

### Q: 如何获取帮助？

**渠道**：

- 查看 [文档](Home)
- 在 [GitHub Issues](../../issues) 提问
- 查看 [Mock.js 官方文档](https://github.com/nuysoft/Mock)

### Q: 如何报告 Bug？

**步骤**：

1. 在 [GitHub Issues](../../issues) 搜索是否已有相同问题
2. 创建新 Issue，包含：
   - 浏览器版本
   - MockMonkey 版本
   - 复现步骤
   - 预期行为 vs 实际行为
   - 控制台错误信息（如有）

### Q: 可以用于生产环境吗？

**不建议**

MockMonkey 是开发调试工具，不应在生产环境使用。生产环境应使用专门的 Mock 服务或配置。

### Q: 有计划推出浏览器扩展版吗？

**暂无计划**

当前专注于 Tampermonkey 用户脚本形式，更轻量灵活。
