# 架构说明

本文档介绍 `broadcast-channel-state-sync` 库的内部设计和工作原理。

## 目录

- [整体架构](#整体架构)
- [核心组件](#核心组件)
- [消息协议](#消息协议)
- [状态同步流程](#状态同步流程)
- [目录结构](#目录结构)

---

## 整体架构

```
┌─────────────────────────────────────────────────────────────────────┐
│                         用户应用层                                   │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│    ┌──────────────┐   ┌──────────────┐   ┌──────────────────────┐  │
│    │ Redux Store  │   │ Zustand      │   │ Pinia / MobX         │  │
│    └──────┬───────┘   └──────┬───────┘   └──────────┬───────────┘  │
│           │                  │                      │              │
├───────────┼──────────────────┼──────────────────────┼──────────────┤
│           │                  │                      │              │
│    ┌──────▼───────┐   ┌──────▼───────┐   ┌─────────▼──────────┐   │
│    │ ReduxAdapter │   │ZustandAdapter│   │PiniaAdapter/MobX   │   │
│    └──────┬───────┘   └──────┬───────┘   └─────────┬──────────┘   │
│           │                  │                      │              │
│           └──────────────────┼──────────────────────┘              │
│                              │                                     │
│                     ┌────────▼────────┐                            │
│                     │  BaseAdapter    │  ← 适配器基类               │
│                     └────────┬────────┘                            │
│                              │                                     │
├──────────────────────────────┼─────────────────────────────────────┤
│                              │                                     │
│               ┌──────────────▼──────────────┐                      │
│               │  BroadcastChannelManager    │  ← 核心管理器         │
│               │  - 消息发送/接收             │                      │
│               │  - 状态初始化同步            │                      │
│               │  - 重试机制                  │                      │
│               └──────────────┬──────────────┘                      │
│                              │                                     │
├──────────────────────────────┼─────────────────────────────────────┤
│                              │                                     │
│               ┌──────────────▼──────────────┐                      │
│               │    BroadcastChannel API     │  ← 浏览器原生 API     │
│               └─────────────────────────────┘                      │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 核心组件

### 1. BroadcastChannelManager

**文件位置：** `src/core/BroadcastChannelManager.ts`

核心管理器类，负责所有底层通信逻辑。

**主要职责：**
- 创建和管理 BroadcastChannel 实例
- 发送状态更新消息
- 接收并处理来自其他标签页的消息
- 新标签页的状态初始化
- 重试和超时控制

**关键属性：**

```typescript
class BroadcastChannelManager<T> {
  private channel: BroadcastChannel;        // 浏览器原生 Channel
  private stateManager: StateManager<T>;    // 状态管理器接口
  private options: Required<BroadcastChannelOptions>;  // 配置选项
  private instanceId: string;               // 当前实例 ID
  private messageQueue: BroadcastMessage<T>[] = [];    // 消息队列
  private isInitialized: boolean = false;   // 初始化状态
  private isSyncing: boolean = false;       // 同步进行中标志
}
```

**核心方法：**

| 方法 | 描述 |
|------|------|
| `constructor(stateManager, options)` | 初始化 Channel 并开始状态同步 |
| `broadcastState(newState)` | 向其他标签页广播状态更新 |
| `destroy()` | 清理资源，关闭 Channel |
| `handleMessage(event)` | 处理接收到的消息 |
| `requestInitialState()` | 请求其他标签页的初始状态 |

### 2. BaseAdapter

**文件位置：** `src/core/BaseAdapter.ts`

适配器基类，为各个状态管理库的适配器提供统一接口。

```typescript
abstract class BaseAdapter<T> {
  protected manager: BroadcastChannelManager<T>;

  constructor(options: BaseAdapterOptions<T>) {
    this.manager = new BroadcastChannelManager(
      this.createStateManager(),
      options.options
    );
  }

  protected abstract createStateManager(): StateManager<T>;

  protected broadcastState(newState: Partial<T>): Promise<void> {
    return this.manager.broadcastState(newState);
  }

  destroy(): void {
    this.manager.destroy();
  }
}
```

### 3. 适配器实现

每个状态管理库有对应的适配器：

| 适配器 | 文件 | 监听机制 | 更新机制 |
|--------|------|----------|----------|
| ReduxAdapter | `src/adapters/redux.ts` | store.subscribe | dispatch(setState) |
| ZustandAdapter | `src/adapters/zustand.ts` | store.subscribe | store.setState |
| PiniaAdapter | `src/adapters/pinia.ts` | store.$subscribe | store.$patch |
| MobXAdapter | `src/adapters/mobx.ts` | autorun | runInAction |

### 4. StateManager 接口

**文件位置：** `src/types/index.ts`

定义了与 BroadcastChannelManager 交互的标准接口：

```typescript
interface StateManager<T> {
  getState: () => T;                      // 获取当前状态
  setState: (state: Partial<T>) => void;  // 更新状态
}
```

---

## 消息协议

### 消息类型

```typescript
type MessageType =
  | 'STATE_UPDATE'      // 状态更新
  | 'STATE_REQUEST'     // 请求初始状态
  | 'STATE_RESPONSE'    // 响应初始状态
  | 'STATE_SYNC_START'  // 开始同步（新标签页加入）
  | 'STATE_SYNC_END';   // 同步完成
```

### 消息格式

```typescript
interface BroadcastMessage<T> {
  type: MessageType;        // 消息类型
  id?: string;              // 消息 ID（用于关联请求和响应）
  state?: Partial<T>;       // 状态数据
  timestamp?: number;       // 时间戳
  source?: string;          // 发送者实例 ID
}
```

### 消息流程图

```
新标签页打开时的消息流程：

标签页 A (已存在)                    标签页 B (新打开)
      │                                    │
      │    ◄── STATE_SYNC_START ──────────│  B 广播"我来了"
      │                                    │
      │    ◄── STATE_REQUEST ─────────────│  B 请求状态
      │                                    │
      │─── STATE_RESPONSE ───────────────►│  A 响应当前状态
      │                                    │
      │    ◄── STATE_SYNC_END ────────────│  B 初始化完成
      │                                    │


状态更新时的消息流程：

标签页 A                              标签页 B
      │                                    │
      │  用户操作，状态变化                  │
      │                                    │
      │─── STATE_UPDATE ─────────────────►│  A 广播新状态
      │                                    │
      │                    B 更新本地状态    │
      │                                    │
```

---

## 状态同步流程

### 1. 初始化流程

```
┌─────────────────────────────────────────────────────────────────┐
│ 1. 创建 BroadcastChannelManager                                 │
│    └─► 创建 BroadcastChannel(channelName)                       │
│    └─► 注册 message 事件监听器                                   │
│    └─► 注册 unload 事件监听器（自动清理）                         │
└────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 2. 广播 STATE_SYNC_START                                        │
│    └─► 通知其他标签页：有新实例加入                               │
└────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 3. 发送 STATE_REQUEST                                           │
│    └─► 请求其他标签页发送当前状态                                 │
│    └─► 启动超时计时器                                            │
└────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 4. 等待 STATE_RESPONSE                                          │
│    ├─► 收到响应：合并状态，标记初始化完成                          │
│    └─► 超时：                                                    │
│         ├─► 未达重试上限：重新发送 STATE_REQUEST                  │
│         └─► 达到重试上限：使用本地初始状态，标记初始化完成          │
└────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│ 5. 广播 STATE_SYNC_END                                          │
│    └─► 通知其他标签页：初始化完成                                 │
└────────────────────────────────────────────────────────────────┘
```

### 2. 状态更新流程

```
本地状态变化
     │
     ▼
┌─────────────────────────────────────────┐
│ 适配器检测到状态变化                      │
│ (subscribe / $subscribe / autorun)      │
└─────────────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────────────┐
│ 调用 manager.broadcastState(newState)   │
└─────────────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────────────┐
│ BroadcastChannel.postMessage({          │
│   type: 'STATE_UPDATE',                 │
│   state: newState,                      │
│   source: instanceId,                   │
│   timestamp: Date.now()                 │
│ })                                      │
└─────────────────────────────────────────┘
     │
     ▼
其他标签页收到消息
     │
     ▼
┌─────────────────────────────────────────┐
│ 检查 source !== 本地 instanceId         │
│ (避免处理自己发送的消息)                  │
└─────────────────────────────────────────┘
     │
     ▼
┌─────────────────────────────────────────┐
│ 调用 stateManager.setState(newState)    │
│ 更新本地状态                             │
└─────────────────────────────────────────┘
```

### 3. 消息队列处理

为了避免在初始化过程中丢失消息，使用消息队列机制：

```typescript
// 收到消息时
handleMessage(event: MessageEvent) {
  if (!this.isInitialized) {
    // 初始化未完成，将消息加入队列
    this.messageQueue.push(event.data);
    return;
  }
  // 初始化完成，直接处理
  this.processMessage(event.data);
}

// 初始化完成后
onInitialized() {
  this.isInitialized = true;
  // 处理队列中的消息
  while (this.messageQueue.length > 0) {
    const message = this.messageQueue.shift();
    this.processMessage(message);
  }
}
```

---

## 目录结构

```
src/
├── index.ts                    # 导出入口
├── types/
│   └── index.ts               # 类型定义
│       ├── BroadcastMessage   # 消息格式
│       ├── StateManager       # 状态管理器接口
│       └── BroadcastChannelOptions  # 配置选项
├── core/
│   ├── BroadcastChannelManager.ts  # 核心管理器
│   └── BaseAdapter.ts         # 适配器基类
├── adapters/
│   ├── redux.ts               # Redux 适配器
│   ├── pinia.ts               # Pinia 适配器
│   ├── zustand.ts             # Zustand 适配器
│   └── mobx.ts                # MobX 适配器
└── utils/
    └── index.ts               # 工具函数 (UUID 生成)
```

---

## 技术选型说明

### 为什么使用 BroadcastChannel API？

| 方案 | 优点 | 缺点 |
|------|------|------|
| **BroadcastChannel** | 原生 API、性能好、简单 | 需要现代浏览器 |
| localStorage 事件 | 兼容性好 | 需要序列化、有大小限制 |
| SharedWorker | 功能强大 | 复杂度高、调试困难 |
| Service Worker | 可离线 | 实现复杂、场景不匹配 |

BroadcastChannel 是浏览器专门为跨标签页通信设计的 API，最适合我们的使用场景。

### 为什么使用适配器模式？

1. **解耦** - 核心逻辑与具体状态库分离
2. **可扩展** - 易于添加新的状态库支持
3. **复用** - BaseAdapter 封装通用逻辑
4. **类型安全** - 每个适配器有独立的类型定义

---

## 下一步

- 查看 [开发指南](./DEVELOPMENT.md) 了解如何参与贡献
- 查看源代码深入了解实现细节
