# XXFramework

一个功能完善的 Unity 游戏开发框架

## 框架简介

XXFramework 是基于 Unity 的综合性游戏开发框架，提供了完整的场景管理、UI 管理、资源加载、网络通信等核心功能。

## 主要功能

1. **场景状态管理** - 完善的场景状态控制系统，支持异步加载和加载界面
2. **UI 面板管理** - 分层的 UI 管理系统（CommonPanel + ToolPanel）
3. **资源管理** - 支持 Resources 和 AssetBundle 多种加载方式
4. **网络通信** - 提供 HTTP 和 Socket/WebSocket 通信支持
5. **事件系统** - 基于观察者模式的事件管理器
6. **有限状态机** - FSM 状态管理工具
7. **工具库** - 丰富的工具类（文件处理、加密、压缩等）
8. **编辑器扩展** - 提高开发效率的编辑器工具

## 核心模块

- **SceneState** - 场景状态管理
- **PanelManager** - UI 面板管理
- **AssetManager** - 资源加载管理
- **NetWork** - 网络通信
- **EventManager** - 事件系统
- **FsmManager** - 有限状态机
- **Singleton** - 单例模式工具

## 快速开始

框架入口位于 `Assets/XXFramework/Scripts/LoopProject.cs`

详细的框架说明请查看 [框架总结.md](框架总结.md)

## 框架特点

- ✅ 模块化设计，低耦合
- ✅ 单例模式管理核心组件
- ✅ 基于接口和抽象类，易于扩展
- ✅ 完善的工具类库
- ✅ 清晰的代码组织结构

## 目录结构

```
Assets/XXFramework/Scripts/
├── AssetManager/      # 资源管理
├── Data/             # 数据管理
├── Editor/           # 编辑器工具
├── Encrypt/          # 加密模块
├── Manager/          # 管理器
├── NetWork/          # 网络通信
├── PanelManager/     # UI面板管理
├── SceneState/       # 场景状态
├── Tool/             # 工具库
│   ├── Event/        # 事件系统
│   ├── FSM/          # 有限状态机
│   ├── Singleton/    # 单例模式
│   ├── FloderTool/   # 文件处理
│   ├── Util/         # 实用工具
│   └── ZIP/          # 压缩工具
└── Version/          # 版本管理
```

## 技术支持

如有问题或建议，欢迎提交 Issue。

