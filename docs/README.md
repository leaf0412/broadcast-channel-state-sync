# broadcast-channel-state-sync 文档

一个用于在浏览器标签页之间同步状态的 TypeScript 库，基于 BroadcastChannel API。

## 文档目录

| 文档 | 描述 |
|------|------|
| [新手入门](./GETTING_STARTED.md) | 快速上手指南，从零开始使用本库 |
| [架构说明](./ARCHITECTURE.md) | 了解库的内部设计和工作原理 |
| [开发指南](./DEVELOPMENT.md) | 本地开发、构建和贡献代码 |

## 核心功能

- **跨标签页状态同步** - 使用 BroadcastChannel API 实现多标签页间的状态共享
- **多框架支持** - 内置 Redux、Pinia、Zustand、MobX 适配器
- **类型安全** - 完整的 TypeScript 支持
- **可靠性保证** - 自动重试机制和超时控制
- **即插即用** - 简单的 API，快速集成到现有项目

## 适用场景

- 多标签页打开同一 Web 应用时的状态同步
- 购物车在多个标签页间保持一致
- 用户登录/登出状态的即时同步
- 主题、语言等用户偏好设置的同步
- 协作应用中的实时状态共享

## 快速开始

```bash
# 安装
npm install broadcast-channel-state-sync
```

```typescript
// 最简示例
import { BroadcastChannelManager } from 'broadcast-channel-state-sync';

const manager = new BroadcastChannelManager({
  getState: () => myState,
  setState: (newState) => { Object.assign(myState, newState); }
});

// 广播状态更新到其他标签页
manager.broadcastState({ count: 1 });
```

详细教程请参阅 [新手入门文档](./GETTING_STARTED.md)。

## 浏览器兼容性

本库依赖 [BroadcastChannel API](https://developer.mozilla.org/zh-CN/docs/Web/API/BroadcastChannel)，支持以下浏览器：

- Chrome 54+
- Firefox 38+
- Safari 15.4+
- Edge 79+

## 许可证

MIT
