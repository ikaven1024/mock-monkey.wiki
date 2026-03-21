# 导入导出规则

MockMonkey 支持规则的批量导入导出，方便规则备份和团队协作。

## 导出规则

### 操作步骤

1. 打开 MockMonkey 面板
2. 切换到"添加"标签页
3. 点击"导出规则"按钮
4. 规则将以 JSON 格式复制到剪贴板

<!-- TODO: 添加导出按钮截图 -->

### 导出格式

导出的 JSON 文件格式：

```json
{
  "version": "1.0.0",
  "exportDate": "2025-03-16T15:30:00.000Z",
  "rules": [
    {
      "id": "uuid-1",
      "pattern": "https://api.example.com/user/info",
      "response": {
        "code": 0,
        "data": {
          "id": 1,
          "name": "张三"
        }
      },
      "options": {
        "delay": 0,
        "status": 200
      },
      "enabled": true,
      "createdAt": "2025-03-16T10:00:00.000Z"
    }
  ]
}
```

### 导出场景

- **备份规则**：定期备份，防止意外丢失
- **分享给团队**：统一开发环境的 Mock 规则
- **环境迁移**：在不同设备间同步规则
- **版本管理**：将规则文件纳入版本控制

## 导入规则

### 操作步骤

1. 打开 MockMonkey 面板
2. 切换到"添加"标签页
3. 点击"导入规则"按钮
4. 粘贴规则 JSON 内容
5. 点击确认导入

<!-- TODO: 添加导入对话框截图 -->

### 导入选项

导入时会提示选择：

- **覆盖模式**：清空现有规则，使用导入的规则
- **合并模式**：保留现有规则，添加导入的新规则

### 冲突处理

当导入的规则与现有规则 URL 相同时：

- 合并模式下，会提示是否覆盖
- 可选择"跳过"、"覆盖"或"重命名"

## 规则文件管理

### 手动编辑规则文件

导出的规则 JSON 可以用文本编辑器编辑：

```json
{
  "version": "1.0.0",
  "exportDate": "2025-03-16T15:30:00.000Z",
  "rules": [
    {
      "id": "rule-1",
      "pattern": "/\\/api\\/user\\/\\d+/",
      "response": {
        "id": "@ctx.params.id",
        "name": "@cname"
      },
      "options": {
        "delay": 500,
        "status": 200
      },
      "enabled": true
    }
  ]
}
```

### 文件命名建议

建议按项目/环境组织规则文件：

```
mockmonkey-rules/
├── project-a-dev.json        # 项目A开发环境
├── project-a-test.json       # 项目A测试环境
├── project-b-dev.json        # 项目B开发环境
└── common.json               # 通用规则
```

## 团队协作

### 协作流程

1. **创建团队规则库**

   项目中创建 `.mockmonkey` 目录存放规则文件：

   ```
   my-project/
   ├── .mockmonkey/
   │   ├── api-rules.json
   │   └── README.md
   └── src/
   ```

2. **版本控制**

   将规则文件提交到 Git：

   ```bash
   git add .mockmonkey/api-rules.json
   git commit -m "docs: add MockMonkey rules"
   ```

3. **团队共享**

   在项目 README 中说明规则使用：

   ```markdown
   ## 开发环境

   本项目使用 MockMonkey 进行接口模拟。

   1. 安装 Tampermonkey 和 MockMonkey 脚本
   2. 导入 `.mockmonkey/api-rules.json`
   3. 启用规则即可使用
   ```

### 规则模板

创建项目规则模板，方便新成员快速上手：

```json
{
  "version": "1.0.0",
  "project": "My Project",
  "description": "Project API Mock Rules",
  "rules": [
    {
      "name": "用户信息",
      "pattern": "/\\/api\\/user\\/info/",
      "response": {...},
      "enabled": true
    },
    {
      "name": "登录接口",
      "pattern": "/\\/api\\/login/",
      "response": {...},
      "enabled": true
    }
  ]
}
```

## 场景示例

### 场景 1：多环境切换

**开发环境** (`dev.json`):

```json
{
  "rules": [
    {
      "pattern": "/\\/api\\/user.*/",
      "response": {
        "code": 0,
        "data": {
          "name": "开发测试用户"
        }
      },
      "enabled": true
    }
  ]
}
```

**测试环境** (`test.json`):

```json
{
  "rules": [
    {
      "pattern": "/\\/api\\/user.*/",
      "response": {
        "code": 0,
        "data": {
          "name": "测试用户"
        }
      },
      "enabled": true
    }
  ]
}
```

根据需要导入不同环境的规则文件。

### 场景 2：按模块组织

**用户模块** (`user-rules.json`):

```json
{
  "rules": [
    {
      "pattern": "/\\/api\\/user.*/",
      "response": {...}
    },
    {
      "pattern": "/\\/api\\/login/",
      "response": {...}
    }
  ]
}
```

**订单模块** (`order-rules.json`):

```json
{
  "rules": [
    {
      "pattern": "/\\/api\\/orders.*/",
      "response": {...}
    }
  ]
}
```

根据当前开发的功能模块导入对应规则。

## 注意事项

### 安全性

- ⚠️ 规则文件可能包含敏感数据（如测试账号）
- 不要将包含真实数据的规则文件提交到公开仓库
- 建议使用占位符或脱敏数据

### 兼容性

- 不同版本的 MockMonkey 可能支持不同的规则格式
- 导入前确认版本兼容性
- 旧版本规则可能需要手动升级

### 性能

- 规则数量过多可能影响匹配性能
- 建议定期清理不用的规则
- 使用正则合并相似规则

## 最佳实践

### 1. 规则注释

虽然 JSON 不支持注释，但可以使用 `name` 字段说明：

```json
{
  "name": "用户信息接口 - 开发环境",
  "pattern": "/api/user/info",
  "response": {...}
}
```

### 2. 规则分组

在规则文件中用注释（删除后导入）说明分组：

```json
{
  "rules": [
    // ====== 用户模块 ======
    { "pattern": "/api/user/info", ... },
    { "pattern": "/api/user/login", ... },

    // ====== 订单模块 ======
    { "pattern": "/api/orders/list", ... }
  ]
}
```

### 3. 版本管理

为规则文件添加版本信息：

```json
{
  "version": "1.0.0",
  "updatedAt": "2025-03-16",
  "changelog": "添加用户模块接口",
  "rules": [...]
}
```

### 4. 规则验证

导入前验证 JSON 格式：

```bash
# 使用 jq 验证
cat rules.json | jq .
```

或在线 JSON 验证工具。
