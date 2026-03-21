# 全局 API 参考

MockMonkey 在浏览器全局对象 `window.mockMonkey` 上暴露了 API，可在控制台直接调用。

## 访问全局对象

```javascript
// 检查 MockMonkey 是否已加载
console.log(typeof mockMonkey); // "object"

// 访问全局 API
console.log(mockMonkey);
```

## API 方法

### add(pattern, response, options?)

添加一条 Mock 规则。

**参数**：

- `pattern` (string | RegExp): URL 匹配模式（字符串或正则表达式）
- `response` (any): 响应数据（JSON 对象）
- `options` (object, 可选): 配置选项
  - `delay` (number): 响应延迟（毫秒），默认 0
  - `status` (number): HTTP 状态码，默认 200

**返回值**：void

**示例**：

```javascript
// 简单添加
mockMonkey.add('/api/user', {
  code: 0,
  data: { name: '张三' }
});

// 带选项添加
mockMonkey.add('/api/login', {
  code: 0,
  token: 'abc123'
}, {
  delay: 500,
  status: 200
});

// 使用带参数 URL
mockMonkey.add(/\/api\/user\/\d+/, {
  code: 0,
  data: { id: 1, name: '用户' }
});
```

---

### remove(pattern)

删除指定 URL 模式的规则。

**参数**：

- `pattern` (string | RegExp): URL 匹配模式

**返回值**：boolean（是否删除成功）

**示例**：

```javascript
// 删除规则
mockMonkey.remove('/api/user');

// 删除正则规则
mockMonkey.remove(/\/api\/user\/\d+/);
```

---

### clear()

清空所有 Mock 规则。

**返回值**：void

**示例**：

```javascript
mockMonkey.clear();
console.log('所有规则已清空');
```

---

### list()

在控制台打印所有 Mock 规则。

**返回值**：void（只打印到控制台）

**示例**：

```javascript
mockMonkey.list();
```

---

### listRequests()

在控制台打印所有网络请求记录。

**返回值**：void（只打印到控制台）

**示例**：

```javascript
mockMonkey.listRequests();
```

---

### clearRequests()

清空所有网络请求记录。

**返回值**：void

**示例**：

```javascript
mockMonkey.clearRequests();
console.log('请求记录已清空');
```

## 内部对象

### manager

访问 MockManager 实例，管理规则的核心对象。

**属性**：

- `rules`: MockRule 数组
- `add(pattern, response, options)`: 添加规则
- `remove(pattern)`: 删除规则
- `findMatch(url)`: 查找匹配的规则

**示例**：

```javascript
// 查找匹配某 URL 的规则
const match = mockMonkey.manager.findMatch('https://api.example.com/user/info');
console.log(match);

// 遍历所有规则
mockMonkey.manager.rules.forEach(rule => {
  console.log(rule.pattern, rule.enabled);
});
```

---

### recorder

访问 RequestRecorder 实例，记录网络请求的对象。

**属性**：

- `getRequests()`: 获取所有请求记录（返回 NetworkRequest 数组）
- `clear()`: 清空请求记录
- `subscribe(callback)`: 订阅请求变化

**示例**：

```javascript
// 查看请求数量
const requests = mockMonkey.recorder.getRequests();
console.log(`记录数: ${requests.length}`);

// 查看最近的请求
const latest = requests[requests.length - 1];
console.log('最新请求:', latest);
```

## 实用示例

### 示例 1：快速切换环境

```javascript
// 开发环境规则
const devRules = [
  { pattern: '/api/user', response: { env: 'dev' } },
  { pattern: '/api/order', response: { env: 'dev' } }
];

// 测试环境规则
const testRules = [
  { pattern: '/api/user', response: { env: 'test' } },
  { pattern: '/api/order', response: { env: 'test' } }
];

// 切换到开发环境
function useDev() {
  mockMonkey.clear();
  devRules.forEach(r => mockMonkey.add(r.pattern, r.response));
  console.log('已切换到开发环境');
}

// 切换到测试环境
function useTest() {
  mockMonkey.clear();
  testRules.forEach(r => mockMonkey.add(r.pattern, r.response));
  console.log('已切换到测试环境');
}

// 使用
useDev();  // 开发环境
useTest(); // 测试环境
```

### 示例 2：批量导入规则

```javascript
const rules = [
  {
    pattern: '/api/user/info',
    response: { code: 0, data: { id: 1, name: '张三' } }
  },
  {
    pattern: '/api/user/login',
    response: { code: 0, token: 'mock-token-123' }
  },
  {
    // 使用带参数 URL 匹配
    pattern: 'https://api.example.com/api/orders/:id',
    response: { code: 0, data: { id: '@ctx.params.id', status: 'pending' } }
  }
];

// 批量添加
rules.forEach(rule => {
  mockMonkey.add(rule.pattern, rule.response);
});

console.log(`已导入 ${rules.length} 条规则`);
```

### 示例 3：统计分析

```javascript
// 统计请求信息
function analyzeRequests() {
  const requests = mockMonkey.recorder.getRequests();

  const total = requests.length;
  const mocked = requests.filter(r => r.mocked).length;
  const real = total - mocked;

  // 统计各方法数量
  const methods = {};
  requests.forEach(r => {
    methods[r.method] = (methods[r.method] || 0) + 1;
  });

  // 统计各状态码数量
  const statusCodes = {};
  requests.forEach(r => {
    statusCodes[r.status] = (statusCodes[r.status] || 0) + 1;
  });

  console.log('=== 请求统计 ===');
  console.log(`总数: ${total}`);
  console.log(`Mock: ${mocked} (${(mocked/total*100).toFixed(1)}%)`);
  console.log(`真实: ${real} (${(real/total*100).toFixed(1)}%)`);
  console.log('方法分布:', methods);
  console.log('状态码分布:', statusCodes);
}

analyzeRequests();
```

### 示例 4：测试特定接口

```javascript
// 测试用户接口
async function testUserAPI() {
  // 添加 Mock 规则
  mockMonkey.add('/api/user/info', {
    code: 0,
    data: {
      id: 1,
      name: '测试用户',
      email: 'test@example.com'
    }
  });

  // 发起请求
  const response = await fetch('/api/user/info');
  const data = await response.json();

  console.log('Mock 响应:', data);

  // 清理规则
  mockMonkey.remove('/api/user/info');
}

testUserAPI();
```

## 调试技巧

### 查看所有规则

```javascript
console.table(mockMonkey.list().map(r => ({
  Pattern: r.pattern.toString(),
  Enabled: r.enabled,
  Status: r.options?.status || 200,
  Delay: r.options?.delay || 0
})));
```

### 查看请求日志

```javascript
mockMonkey.listRequests().forEach((r, i) => {
  console.log(`[${i + 1}] ${r.method} ${r.url} - ${r.status} ${r.isMocked ? '✅' : ''}`);
});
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

## 类型定义

```typescript
interface MockMonkey {
  // 规则管理
  add(pattern: string | RegExp, response: any, options?: MockRuleOptions): void;
  remove(pattern: string | RegExp): void;
  clear(): void;
  list(): void;  // 只打印到控制台，不返回值

  // 请求记录
  listRequests(): void;  // 只打印到控制台，不返回值
  clearRequests(): void;

  // 内部对象
  manager: MockManager;
  recorder: RequestRecorder;
  methods: MockMonkeyMethods;
}

interface MockMonkeyMethods {
  add(name: string, code: string, description?: string): void;
  remove(name: string): void;
  clear(): void;
  list(): void;
  manager: MethodManager;
}

interface MockRule {
  id: string;
  pattern: string | RegExp;
  response: any;
  options?: MockRuleOptions;
  enabled: boolean;
  createdAt: number;  // Unix timestamp, not Date
}

interface MockRuleOptions {
  delay?: number;
  status?: number;
}

interface NetworkRequest {
  id: string;
  method: string;
  url: string;
  status: number;
  duration: number;
  mocked: boolean;  // 注意：是 mocked，不是 isMocked
  response?: any;
  timestamp: number;  // Unix timestamp, not Date
}
```

## 注意事项

1. **API 仅在浏览器控制台可用**：不能在脚本代码中使用（除非明确注入）
2. **规则立即生效**：添加规则后无需刷新页面
3. **正则表达式**：传入字符串形式的正则需要用 `/pattern/` 格式
4. **响应数据**：支持 Mock.js 占位符语法
5. **错误处理**：API 调用失败通常返回 `false` 或 `undefined`
