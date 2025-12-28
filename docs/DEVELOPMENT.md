# 开发指南

本文档介绍如何在本地搭建开发环境、构建项目以及贡献代码。

## 目录

- [环境要求](#环境要求)
- [快速开始](#快速开始)
- [项目结构](#项目结构)
- [开发命令](#开发命令)
- [运行示例](#运行示例)
- [代码规范](#代码规范)
- [提交规范](#提交规范)
- [发布流程](#发布流程)

---

## 环境要求

- **Node.js**: >= 18.0.0
- **包管理器**: npm / pnpm / yarn
- **操作系统**: macOS / Linux / Windows

---

## 快速开始

```bash
# 1. 克隆仓库
git clone https://github.com/leaf0412/broadcast-channel-state-sync.git
cd broadcast-channel-state-sync

# 2. 安装依赖
npm install

# 3. 构建项目
npm run build

# 4. 运行示例（可选）
cd example/redux
npm install
npm run dev
```

---

## 项目结构

```
broadcast-channel-state-sync/
├── src/                        # 源代码
│   ├── index.ts               # 导出入口
│   ├── types/                 # 类型定义
│   │   └── index.ts
│   ├── core/                  # 核心逻辑
│   │   ├── BroadcastChannelManager.ts
│   │   └── BaseAdapter.ts
│   ├── adapters/              # 状态库适配器
│   │   ├── redux.ts
│   │   ├── pinia.ts
│   │   ├── zustand.ts
│   │   └── mobx.ts
│   └── utils/                 # 工具函数
│       └── index.ts
├── dist/                       # 构建输出
│   ├── index.js               # ESM 格式
│   ├── index.cjs              # CommonJS 格式
│   └── index.d.ts             # TypeScript 声明
├── example/                    # 示例应用
│   ├── redux/                 # Redux 示例
│   ├── zustand/               # Zustand 示例
│   ├── pinia/                 # Pinia 示例
│   └── mobx/                  # MobX 示例
├── docs/                       # 文档
│   ├── README.md
│   ├── GETTING_STARTED.md
│   ├── ARCHITECTURE.md
│   └── DEVELOPMENT.md
├── package.json
├── tsconfig.json              # TypeScript 主配置
├── tsconfig.esm.json          # ESM 编译配置
├── tsconfig.cjs.json          # CJS 编译配置
└── .release-it.json           # 发布配置
```

---

## 开发命令

| 命令 | 描述 |
|------|------|
| `npm run build` | 构建库（生成 ESM、CJS 和类型声明） |
| `npm run prepare` | 安装后自动构建（npm hook） |
| `npm run release` | 发布新版本（使用 release-it） |

### 构建输出

运行 `npm run build` 后，会在 `dist/` 目录生成：

```
dist/
├── index.js      # ESM 模块 (import/export)
├── index.cjs     # CommonJS 模块 (require/module.exports)
└── index.d.ts    # TypeScript 类型声明
```

构建工具使用 [tsup](https://github.com/egoist/tsup)，配置简洁高效。

---

## 运行示例

项目包含 4 个完整的 Todo 应用示例，分别使用不同的状态管理库：

### Redux 示例

```bash
cd example/redux
npm install
npm run dev
```

打开浏览器访问 http://localhost:5173

### Zustand 示例

```bash
cd example/zustand
npm install
npm run dev
```

### Pinia 示例

```bash
cd example/pinia
npm install
npm run dev
```

### MobX 示例

```bash
cd example/mobx
npm install
npm run dev
```

### 测试跨标签页同步

1. 启动任一示例应用
2. 打开浏览器访问应用
3. 复制 URL，在新标签页中打开
4. 在任一标签页添加/修改 Todo
5. 观察另一标签页自动同步更新

---

## 代码规范

### TypeScript

- 使用严格模式 (`strict: true`)
- 所有导出的函数和类必须有类型定义
- 优先使用 `interface` 而非 `type`
- 避免使用 `any`，必要时使用 `unknown`

```typescript
// Good
interface StateManager<T> {
  getState: () => T;
  setState: (state: Partial<T>) => void;
}

// Avoid
type StateManager = any;
```

### 命名约定

| 类型 | 命名方式 | 示例 |
|------|----------|------|
| 类 | PascalCase | `BroadcastChannelManager` |
| 接口 | PascalCase | `StateManager` |
| 函数 | camelCase | `broadcastState` |
| 变量 | camelCase | `messageQueue` |
| 常量 | UPPER_SNAKE_CASE | `DEFAULT_TIMEOUT` |
| 文件 | PascalCase (类) / camelCase (工具) | `BaseAdapter.ts` / `utils.ts` |

### 代码风格

- 使用 2 空格缩进
- 使用单引号
- 语句末尾不加分号（tsup 构建时会处理）
- 保持函数简短，单一职责

---

## 提交规范

使用 [Conventional Commits](https://www.conventionalcommits.org/) 规范：

```
<type>: <description>

[optional body]

[optional footer]
```

### 类型（type）

| 类型 | 描述 |
|------|------|
| `feat` | 新功能 |
| `fix` | Bug 修复 |
| `docs` | 文档更新 |
| `style` | 代码格式（不影响运行的变动） |
| `refactor` | 重构（既非新增功能，也非修复 bug） |
| `test` | 添加测试 |
| `chore` | 构建过程或辅助工具的变动 |

### 示例

```bash
# 新功能
git commit -m "feat: 添加 MobX 适配器支持"

# Bug 修复
git commit -m "fix: 修复初始化时消息丢失问题"

# 文档更新
git commit -m "docs: 更新 README 使用说明"

# 重构
git commit -m "refactor: 优化消息队列处理逻辑"
```

---

## 发布流程

项目使用 [release-it](https://github.com/release-it/release-it) 管理版本发布。

### 发布步骤

```bash
# 1. 确保在主分支且工作区干净
git checkout main
git pull

# 2. 运行发布命令
npm run release

# release-it 会：
# - 提示选择版本号（patch/minor/major）
# - 更新 package.json 版本
# - 创建 git tag
# - 推送到远程仓库
# - 发布到 npm
```

### 版本号说明

遵循 [语义化版本](https://semver.org/lang/zh-CN/) 规范：

- **MAJOR** (主版本): 不兼容的 API 修改
- **MINOR** (次版本): 向后兼容的功能新增
- **PATCH** (修订版本): 向后兼容的问题修复

```
1.2.3
│ │ │
│ │ └── PATCH: Bug 修复
│ └──── MINOR: 新功能
└────── MAJOR: 破坏性变更
```

---

## 添加新适配器

如果你想为其他状态管理库添加支持，请按以下步骤操作：

### 1. 创建适配器文件

```typescript
// src/adapters/your-lib.ts
import { BaseAdapter, BaseAdapterOptions } from '../core/BaseAdapter';
import { StateManager } from '../types';

interface YourLibAdapterOptions<T> extends BaseAdapterOptions<T> {
  store: YourLibStore;
  // 其他选项...
}

export class YourLibAdapter<T> extends BaseAdapter<T> {
  private store: YourLibStore;
  private unsubscribe: () => void;

  constructor(options: YourLibAdapterOptions<T>) {
    super(options);
    this.store = options.store;
    this.setupSubscription();
  }

  protected createStateManager(): StateManager<T> {
    return {
      getState: () => this.store.getState(),
      setState: (state) => this.store.setState(state)
    };
  }

  private setupSubscription() {
    // 监听状态变化
    this.unsubscribe = this.store.subscribe((newState) => {
      this.broadcastState(newState);
    });
  }

  destroy() {
    this.unsubscribe?.();
    super.destroy();
  }
}
```

### 2. 导出适配器

```typescript
// src/index.ts
export { YourLibAdapter } from './adapters/your-lib';
```

### 3. 添加示例

在 `example/` 目录创建对应的示例应用。

### 4. 更新文档

- 更新 README.md
- 更新 GETTING_STARTED.md

---

## 常见问题

### Q: 如何调试 BroadcastChannel 消息？

在浏览器控制台监听消息：

```javascript
const channel = new BroadcastChannel('your-channel-name');
channel.onmessage = (event) => {
  console.log('Received:', event.data);
};
```

### Q: 构建失败怎么办？

1. 检查 Node.js 版本 >= 18
2. 删除 `node_modules` 和 `package-lock.json`
3. 重新运行 `npm install`

### Q: 如何本地测试库？

使用 npm link：

```bash
# 在库目录
npm link

# 在测试项目目录
npm link broadcast-channel-state-sync
```

---

## 贡献代码

1. Fork 仓库
2. 创建特性分支 (`git checkout -b feature/amazing-feature`)
3. 提交更改 (`git commit -m 'feat: 添加某功能'`)
4. 推送到分支 (`git push origin feature/amazing-feature`)
5. 创建 Pull Request

欢迎提交 Issue 和 PR！
