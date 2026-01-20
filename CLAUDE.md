# CLAUDE.md

此文件为 Claude Code (claude.ai/code) 提供项目开发指导。

## 构建命令

```bash
npm run dev      # 启动 Vite 开发服务器
npm run build    # TypeScript 检查 + 生产构建
npm run lint     # 运行 ESLint（配置文件缺失，可忽略）
npm run preview  # 预览生产构建
```

目前未配置测试框架。

## 架构设计

这是一个基于 Excalidraw 的代码结构可视化工具，采用**三层复合架构**：

1. **Excalidraw 画布层**（底层）：官方 Excalidraw 绘图应用
2. **结构体叠加层**（中层）：使用绝对定位的 React 组件
3. **动画 Canvas 层**（顶层，z-index: 1）：用于流动连线动画的 HTML5 Canvas

### 核心模式：通过 customData 实现自定义元素

结构体容器是标准的 Excalidraw `rectangle` 元素，元数据存储在 `customData` 中：
- 通过 `customData.type === 'struct-box'` 识别元素
- 元数据包含：name, fields, methods, description, descriptionTitle, currentView, fontSize, color
- **重要**：底层矩形是透明的（`strokeColor: 'transparent'`, `backgroundColor: 'transparent'`）- 所有视觉效果来自叠加组件
- 初始尺寸：280px × 200px

### 位置同步

所有坐标通过 `utils/position.ts` 中的 `calculateElementPosition()` 进行转换：
- 将 Excalidraw 画布坐标转换为屏幕坐标
- 考虑缩放级别和滚动位置
- 结构体容器使用绝对定位，基础 `pointerEvents: none`
- 交互区域在选中时选择性启用 `pointerEvents: auto`

### 状态流

无外部状态库。变更流程：
1. 用户操作 → `setState`
2. `excalidrawAPI.updateScene()` 更新画布
3. Excalidraw `onChange` 处理器同步回 React 层

### 事件处理策略

- 基础叠加层设置 `pointerEvents: none` 让事件穿透到 Excalidraw
- 交互区域（标题栏、选中时的内容区）切换 `pointerEvents: auto`
- 拖拽处理使用全局 `document` 事件监听器跟踪画布外的鼠标
- 拖拽增量按缩放因子缩放以保持一致的移动
- 连线模式下，点击标题栏始终触发 `onSelect()`，无论选中状态

### 连线系统

按 `C` 键或点击"Connect"按钮进入连线模式：
1. 点击第一个结构体（显示"起点"标签）
2. 点击第二个结构体
3. 连线创建完成，自动退出连线模式

按 `Escape` 取消连线模式。连线存储在组件状态中，由 `FlowingLines.tsx` 使用 Canvas API 渲染。

### 动画

`useAnimation.ts` hook 管理 `requestAnimationFrame` 循环：
- 三种线条样式：直线、曲线（二次贝塞尔）、正交（直角）
- 特性：流动虚线、带渐变的动画圆点、方向箭头
- 仅在存在连线时运行
- 禁用时清除画布（修复清除后"静态线条"问题）

## 键盘快捷键

| 按键 | 功能 |
|------|------|
| `C` | 切换连线模式 |
| `Escape` | 退出连线模式 |

## 关键文件

| 文件 | 用途 |
|------|------|
| `components/ExcalidrawWrapper.tsx` | 主编排组件、工具栏、状态管理、导入/导出 |
| `components/StructBox/StructBoxContainer.tsx` | 结构体容器，视图切换、拖拽处理、颜色配置 |
| `components/PropertiesPanel.tsx` | 左侧边栏：颜色、字号、线条样式、信息显示 |
| `components/StructBox/FieldsView.tsx` | 字段列表视图，支持展开/折叠、可编辑 |
| `components/StructBox/MethodsView.tsx` | 方法列表视图，支持展开/折叠、可编辑 |
| `components/StructBox/DescriptionView.tsx` | 描述/信息视图，标题和内容可编辑 |
| `hooks/useExcalidrawSync.ts` | 同步 Excalidraw 状态到 React，RAF 节流，导入功能 |
| `hooks/useAnimation.ts` | 流动连线的 Canvas 动画循环 |
| `utils/position.ts` | 视口坐标转换 |
| `types/index.ts` | TypeScript 类型定义，`createDefaultStructBox()` 辅助函数 |

## 工具栏按钮

- **Import**：加载包含结构体定义和连线的 JSON 文件
- **Add Struct**：在视口中心创建新结构体
- **Connect [C]**：切换连线模式，用于在结构体之间创建连线
- **Clear Lines**：删除所有连线（仅在存在连线时可见）
- **Clear All**：删除所有结构体和连线（需确认）

## 属性面板（左侧）

选中结构体后可见：
- **Color**：6 种预设颜色 + 自定义十六进制颜色输入
- **Font Size**：S/M/L 选项
- **Line Style**：直线、曲线、正交
- **Info**：显示描述预览和字段/方法数量

## 技术说明

- **颜色系统**：6 种预设（blue, green, black, orange, red, gray）+ 自定义十六进制颜色，通过 `getColorConfig()` 自动生成浅色/渐变变体
- **字号**：三个级别（s/m/l），通过 CSS 类 `.font-size-s`, `.font-size-m`, `.font-size-l`
- **视图循环**：固定数组 `['description', 'fields', 'methods']`
- **元数据更新**：使用展开运算符浅合并（无深度合并）
- **Vite 配置**：设置 `process.env.IS_PREACT = 'false'` 以兼容 Excalidraw
- **内容溢出**：长方法签名左对齐，右侧截断，通过 `.item-signature` 的 `overflow: hidden` 和 `white-space: nowrap` 实现

## 导入 JSON 格式

```json
{
  "structs": [
    {
      "name": "结构体名称",
      "fields": [
        { "name": "字段名", "type": "string", "description": "..." }
      ],
      "methods": [
        { "name": "方法名", "params": "arg: type", "returnType": "void", "description": "..." }
      ],
      "description": "...",
      "descriptionTitle": "概述"
    }
  ],
  "connections": [
    { "from": "结构体A", "to": "结构体B" }
  ]
}
```

## 跨设备开发工作流

本项目使用 `progress.md` 在多台设备间同步开发进度。

### 命令

| 用户说 | 操作 |
|--------|------|
| "推送" / "sync" / "push" | 更新 `progress.md`，提交所有更改，推送到 GitHub |
| "继续开发" / "读取进度" | 读取 `progress.md` 了解之前的进度 |

### Sync 命令行为

当用户说"推送"、"sync"或"push"时：
1. 更新 `progress.md` 记录最新更改和决策
2. `git add -A`
3. `git commit` 并附描述性消息
4. `git push`

### 在另一台设备上

1. 用户先运行 `git pull`
2. 用户告诉 Claude Code "继续开发"或类似指令
3. 读取 `progress.md` 了解上下文并继续工作

### GitHub 仓库

https://github.com/qs3c/struct_element.git
