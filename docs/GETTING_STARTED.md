# 新手入门指南

本指南将帮助你快速了解和使用 `broadcast-channel-state-sync` 库，实现浏览器多标签页之间的状态同步。

## 目录

- [什么是跨标签页状态同步？](#什么是跨标签页状态同步)
- [安装](#安装)
- [核心概念](#核心概念)
- [快速开始](#快速开始)
- [使用适配器](#使用适配器)
  - [Redux 适配器](#redux-适配器)
  - [Zustand 适配器](#zustand-适配器)
  - [Pinia 适配器](#pinia-适配器)
  - [MobX 适配器](#mobx-适配器)
- [配置选项](#配置选项)
- [常见问题](#常见问题)

---

## 什么是跨标签页状态同步？

当用户在浏览器中打开多个标签页访问同一个 Web 应用时，每个标签页都有独立的 JavaScript 运行环境。这意味着：

- 在标签页 A 中添加的购物车商品，标签页 B 看不到
- 在标签页 A 中登出，标签页 B 仍然显示登录状态
- 用户切换主题后，其他标签页不会自动更新

`broadcast-channel-state-sync` 使用浏览器原生的 [BroadcastChannel API](https://developer.mozilla.org/zh-CN/docs/Web/API/BroadcastChannel) 解决这个问题，让所有标签页的状态保持同步。

```
┌─────────────────┐      BroadcastChannel      ┌─────────────────┐
│    标签页 A      │ ◄──────────────────────► │    标签页 B      │
│   state: {...}  │                           │   state: {...}  │
└─────────────────┘                           └─────────────────┘
         ▲                                             ▲
         │            BroadcastChannel                 │
         └──────────────────┬──────────────────────────┘
                            │
                            ▼
                  ┌─────────────────┐
                  │    标签页 C      │
                  │   state: {...}  │
                  └─────────────────┘
```

---

## 安装

```bash
# 使用 npm
npm install broadcast-channel-state-sync

# 使用 pnpm
pnpm add broadcast-channel-state-sync

# 使用 yarn
yarn add broadcast-channel-state-sync
```

---

## 核心概念

### 1. StateManager（状态管理器）

这是一个简单的接口，描述了如何获取和设置状态：

```typescript
interface StateManager<T> {
  getState: () => T;          // 获取当前状态
  setState: (state: Partial<T>) => void;  // 更新状态
}
```

### 2. BroadcastChannelManager（广播管理器）

核心类，负责：
- 创建和管理 BroadcastChannel
- 发送和接收状态更新消息
- 处理新标签页的状态初始化

### 3. Adapter（适配器）

适配器将 `BroadcastChannelManager` 与具体的状态管理库（如 Redux、Zustand）连接起来，让你无需手动处理状态同步逻辑。

---

## 快速开始

### 方式一：基础用法（不使用状态管理库）

如果你的项目没有使用状态管理库，可以直接使用 `BroadcastChannelManager`：

```typescript
import { BroadcastChannelManager } from 'broadcast-channel-state-sync';

// 1. 定义你的状态类型
interface AppState {
  count: number;
  theme: 'light' | 'dark';
}

// 2. 创建你的状态对象
let appState: AppState = {
  count: 0,
  theme: 'light'
};

// 3. 创建状态管理器
const stateManager = {
  getState: () => appState,
  setState: (newState: Partial<AppState>) => {
    appState = { ...appState, ...newState };
    // 这里可以触发 UI 更新
    console.log('状态已更新:', appState);
  }
};

// 4. 创建 BroadcastChannelManager 实例
const manager = new BroadcastChannelManager<AppState>(stateManager, {
  channelName: 'my-app-state'  // 自定义频道名称
});

// 5. 广播状态更新（当状态改变时调用）
function incrementCount() {
  const newCount = appState.count + 1;
  appState.count = newCount;
  manager.broadcastState({ count: newCount });
}

// 6. 页面卸载时清理资源
window.addEventListener('unload', () => {
  manager.destroy();
});
```

### 方式二：使用适配器（推荐）

如果你使用了状态管理库，使用适配器会更简单。请参阅下一节 [使用适配器](#使用适配器)。

---

## 使用适配器

### Redux 适配器

**第 1 步：定义 Slice**

在你的 Redux slice 中，需要添加一个 `setState` reducer 来处理从其他标签页接收到的状态：

```typescript
// store/slices/todo.ts
import { createSlice, PayloadAction } from '@reduxjs/toolkit';

interface Todo {
  id: string;
  text: string;
  completed: boolean;
}

interface TodoState {
  todos: Todo[];
  filter: 'all' | 'active' | 'completed';
}

const initialState: TodoState = {
  todos: [],
  filter: 'all'
};

const todoSlice = createSlice({
  name: 'todo',
  initialState,
  reducers: {
    addTodo: (state, action: PayloadAction<string>) => {
      state.todos.push({
        id: Date.now().toString(),
        text: action.payload,
        completed: false
      });
    },
    toggleTodo: (state, action: PayloadAction<string>) => {
      const todo = state.todos.find(t => t.id === action.payload);
      if (todo) todo.completed = !todo.completed;
    },
    // ⚠️ 必须添加此 reducer，用于接收跨标签页的状态更新
    setState: (state, action: PayloadAction<Partial<TodoState>>) => {
      return { ...state, ...action.payload };
    }
  }
});

export const { addTodo, toggleTodo, setState } = todoSlice.actions;
export default todoSlice;
```

**第 2 步：配置 Store 和适配器**

```typescript
// store/index.ts
import { configureStore } from '@reduxjs/toolkit';
import { ReduxAdapter } from 'broadcast-channel-state-sync';
import todoSlice from './slices/todo';

// 创建 store
export const store = configureStore({
  reducer: {
    todo: todoSlice.reducer
  }
});

// 创建并初始化 Redux 适配器
const adapter = new ReduxAdapter({
  store,
  slices: {
    todo: todoSlice  // 传入需要同步的 slice
  },
  options: {
    channelName: 'todo-app-channel',
    syncTimeout: 5000,
    retryAttempts: 3
  }
});

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

**第 3 步：正常使用 Redux**

```typescript
// App.tsx
import { useDispatch, useSelector } from 'react-redux';
import { addTodo, toggleTodo } from './store/slices/todo';

function App() {
  const todos = useSelector((state: RootState) => state.todo.todos);
  const dispatch = useDispatch();

  const handleAdd = () => {
    dispatch(addTodo('新任务'));
    // 状态会自动同步到其他标签页！
  };

  return (
    <div>
      <button onClick={handleAdd}>添加任务</button>
      <ul>
        {todos.map(todo => (
          <li key={todo.id} onClick={() => dispatch(toggleTodo(todo.id))}>
            {todo.text}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

### Zustand 适配器

Zustand 适配器使用更简单，不需要额外的配置。

**第 1 步：定义 Store**

```typescript
// store/todoStore.ts
import { create } from 'zustand';

interface Todo {
  id: string;
  text: string;
  completed: boolean;
}

interface TodoState {
  todos: Todo[];
  filter: 'all' | 'active' | 'completed';
  addTodo: (text: string) => void;
  toggleTodo: (id: string) => void;
  setFilter: (filter: TodoState['filter']) => void;
}

export const useTodoStore = create<TodoState>((set) => ({
  todos: [],
  filter: 'all',
  addTodo: (text) => set((state) => ({
    todos: [...state.todos, {
      id: Date.now().toString(),
      text,
      completed: false
    }]
  })),
  toggleTodo: (id) => set((state) => ({
    todos: state.todos.map(todo =>
      todo.id === id ? { ...todo, completed: !todo.completed } : todo
    )
  })),
  setFilter: (filter) => set({ filter })
}));
```

**第 2 步：初始化适配器**

```typescript
// store/index.ts
import { ZustandAdapter } from 'broadcast-channel-state-sync';
import { useTodoStore } from './todoStore';

// 获取 store 的原始 API
const todoStoreApi = useTodoStore;

// 创建 Zustand 适配器
const adapter = new ZustandAdapter({
  stores: {
    todo: todoStoreApi
  },
  options: {
    channelName: 'zustand-todo-channel'
  }
});

export { useTodoStore };
```

**第 3 步：正常使用 Zustand**

```typescript
// App.tsx
import { useTodoStore } from './store';

function App() {
  const { todos, addTodo, toggleTodo } = useTodoStore();

  return (
    <div>
      <button onClick={() => addTodo('新任务')}>添加任务</button>
      <ul>
        {todos.map(todo => (
          <li key={todo.id} onClick={() => toggleTodo(todo.id)}>
            {todo.text}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

---

### Pinia 适配器

**第 1 步：定义 Store**

```typescript
// stores/todo.ts
import { defineStore } from 'pinia';

interface Todo {
  id: string;
  text: string;
  completed: boolean;
}

export const useTodoStore = defineStore('todo', {
  state: () => ({
    todos: [] as Todo[],
    filter: 'all' as 'all' | 'active' | 'completed'
  }),
  actions: {
    addTodo(text: string) {
      this.todos.push({
        id: Date.now().toString(),
        text,
        completed: false
      });
    },
    toggleTodo(id: string) {
      const todo = this.todos.find(t => t.id === id);
      if (todo) todo.completed = !todo.completed;
    }
  }
});
```

**第 2 步：初始化适配器**

```typescript
// stores/index.ts
import { createPinia } from 'pinia';
import { PiniaAdapter } from 'broadcast-channel-state-sync';
import { useTodoStore } from './todo';

export const pinia = createPinia();

// 在应用启动后初始化适配器
export function setupStoreSync() {
  const todoStore = useTodoStore(pinia);

  const adapter = new PiniaAdapter({
    stores: {
      todo: todoStore
    },
    options: {
      channelName: 'pinia-todo-channel'
    }
  });
}
```

**第 3 步：在 main.ts 中初始化**

```typescript
// main.ts
import { createApp } from 'vue';
import App from './App.vue';
import { pinia, setupStoreSync } from './stores';

const app = createApp(App);
app.use(pinia);

// 初始化状态同步
setupStoreSync();

app.mount('#app');
```

---

### MobX 适配器

**第 1 步：定义 Store**

```typescript
// stores/todoStore.ts
import { makeAutoObservable } from 'mobx';
import { MobXAdapter } from 'broadcast-channel-state-sync';

interface Todo {
  id: string;
  text: string;
  completed: boolean;
}

class TodoStore {
  todos: Todo[] = [];
  filter: 'all' | 'active' | 'completed' = 'all';
  private adapter: MobXAdapter<TodoStore> | null = null;

  constructor() {
    makeAutoObservable(this);
    this.initSync();
  }

  private initSync() {
    this.adapter = new MobXAdapter({
      store: this,
      stateKeys: ['todos', 'filter'],  // 指定要同步的属性
      options: {
        channelName: 'mobx-todo-channel'
      }
    });
  }

  addTodo(text: string) {
    this.todos.push({
      id: Date.now().toString(),
      text,
      completed: false
    });
  }

  toggleTodo(id: string) {
    const todo = this.todos.find(t => t.id === id);
    if (todo) todo.completed = !todo.completed;
  }

  setFilter(filter: typeof this.filter) {
    this.filter = filter;
  }

  destroy() {
    this.adapter?.destroy();
  }
}

export const todoStore = new TodoStore();
```

**第 2 步：正常使用 MobX**

```typescript
// App.tsx
import { observer } from 'mobx-react-lite';
import { todoStore } from './stores/todoStore';

const App = observer(() => {
  return (
    <div>
      <button onClick={() => todoStore.addTodo('新任务')}>添加任务</button>
      <ul>
        {todoStore.todos.map(todo => (
          <li key={todo.id} onClick={() => todoStore.toggleTodo(todo.id)}>
            {todo.text}
          </li>
        ))}
      </ul>
    </div>
  );
});

export default App;
```

---

## 配置选项

所有适配器都支持以下配置选项：

| 选项 | 类型 | 默认值 | 描述 |
|------|------|--------|------|
| `channelName` | `string` | `'state_channel'` | BroadcastChannel 的名称，不同应用应使用不同的名称 |
| `syncTimeout` | `number` | `5000` | 状态同步超时时间（毫秒），超时后停止等待其他标签页的响应 |
| `retryAttempts` | `number` | `3` | 同步失败时的重试次数 |
| `retryDelay` | `number` | `1000` | 重试之间的延迟时间（毫秒） |
| `instanceId` | `string` | `crypto.randomUUID()` | 实例标识符，通常不需要手动设置 |

### 示例配置

```typescript
const options = {
  channelName: 'my-unique-app-channel',  // 推荐使用唯一的名称
  syncTimeout: 3000,      // 3 秒超时
  retryAttempts: 5,       // 最多重试 5 次
  retryDelay: 500         // 每次重试间隔 500ms
};
```

---

## 常见问题

### Q1: 为什么状态没有同步到其他标签页？

**检查清单：**

1. **频道名称一致** - 确保所有标签页使用相同的 `channelName`
2. **浏览器支持** - 确认浏览器支持 BroadcastChannel API（Safari 15.4+）
3. **同源策略** - 只有同源的页面才能互相通信
4. **Redux 用户** - 确认是否在 slice 中添加了 `setState` reducer

### Q2: 如何只同步部分状态？

对于 MobX，使用 `stateKeys` 选项指定要同步的属性：

```typescript
new MobXAdapter({
  store: myStore,
  stateKeys: ['todos', 'filter'],  // 只同步这两个属性
  options: { ... }
});
```

对于其他库，你可以在 `setState` 中过滤不需要的属性。

### Q3: 新打开的标签页如何获取初始状态？

本库会自动处理！当新标签页打开时：
1. 新标签页发送 `STATE_REQUEST` 消息
2. 其他标签页响应 `STATE_RESPONSE`，发送当前状态
3. 新标签页接收并初始化状态

### Q4: 如何处理离线场景？

BroadcastChannel 仅在同一浏览器的标签页之间工作，不支持跨设备或离线同步。如果需要这些功能，考虑结合使用 IndexedDB 或后端服务。

### Q5: 性能如何？

- BroadcastChannel 是浏览器原生 API，性能开销很小
- 只有状态变化时才会发送消息
- 消息是异步的，不会阻塞主线程

---

## 下一步

- 查看 [架构说明](./ARCHITECTURE.md) 了解库的内部工作原理
- 查看 [开发指南](./DEVELOPMENT.md) 学习如何参与贡献
- 查看项目中的 `example/` 目录，运行完整的示例应用
