# 代码结构可视化工具 - 项目需求文档

## 项目目标

基于 Excalidraw 开发一个专门用于**代码项目分析和可视化**的工具，用于绘制项目中各个功能模块之间的依赖调用关系。

---

## 核心功能需求

### 1. 自定义结构体容器组件

需要创建一个比 Excalidraw 默认矩形更复杂的可交互容器，类似 draw.io 的 vertical container 但功能更丰富。

#### 组件结构（从上到下）

- **顶部标题栏**：显示结构体/模块名称
- **中间主区域**：可展开/折叠的字段列表（默认视图）
  - 每个字段可以单独展开查看详细信息
  - 支持显示字段名称和类型
- **右滑视图**：方法列表
  - 显示该结构体的所有方法
  - 包含方法名和参数信息
- **左滑视图**：功能描述面板
  - 显示该结构体的功能简述和说明

#### 交互要求

- 支持点击/手势左右滑动切换视图
- 字段和方法列表支持展开/折叠
- 保持视图状态（用户切换后再切回来，展开状态应保留）

### 2. 动态连线效果

在结构体容器之间的连线需要有**流动动画效果**，表示数据流或调用关系：

- 连线上有视觉流动感（如移动的虚线、渐变、或移动的点）
- 动画循环播放
- 性能优化（大量连线时不卡顿）

---

## 技术实现路径

### 方案选择：基于 Excalidraw npm 包（渐进式开发）

**第一阶段**：使用 `@excalidraw/excalidraw` npm 包进行快速原型验证
- 易于维护和升级
- 开发周期更短
- 可以跟随官方更新

**如果遇到无法克服的技术瓶颈**（如位置同步困难、性能问题），再考虑 fork Excalidraw 源码进行深度定制。

### 技术栈

```
- React + TypeScript
- Vite（构建工具）
- @excalidraw/excalidraw（核心库）
- Canvas API / SVG（用于自定义渲染和动画）
```

---

## 具体实现要点

### 1. 自定义元素数据结构

```typescript
interface StructBoxMetadata {
  type: 'struct-box';
  name: string;  // 结构体名称
  fields: Array<{
    name: string;
    type: string;
    expanded: boolean;
  }>;
  methods: Array<{
    name: string;
    params: string;
    returnType?: string;
  }>;
  description: string;  // 功能描述
  currentView: 'fields' | 'methods' | 'description';  // 当前显示的视图
}
```

### 2. 实现策略

由于 Excalidraw 不直接支持自定义元素类型，采用**叠加层方案**：

```jsx
<div style={{ position: 'relative' }}>
  {/* Excalidraw 画布层 */}
  <Excalidraw 
    excalidrawAPI={setExcalidrawAPI}
    onChange={(elements, state) => handleChange(elements, state)}
  />
  
  {/* 自定义组件叠加层 */}
  {structBoxes.map(box => (
    <CustomStructContainer
      key={box.id}
      position={calculatePosition(box, viewportState)}
      data={box.customData}
      onUpdate={(newData) => updateElement(box.id, newData)}
    />
  ))}
  
  {/* 动画效果层 */}
  <canvas 
    ref={animationCanvasRef}
    style={{ position: 'absolute', pointerEvents: 'none' }}
  />
</div>
```

**关键技术点**：
- 使用 Excalidraw 的 `customData` 字段存储自定义元数据
- 通过监听 `onChange` 事件同步 Excalidraw 元素位置与自定义组件
- 使用 `renderTopRightUI` 添加自定义工具栏按钮
- 独立的 Canvas 层用于绘制动画效果，避免影响 Excalidraw 性能

### 3. 连线动画实现思路

**推荐方案：Canvas + requestAnimationFrame**

```typescript
function animateFlowingLines(
  canvas: HTMLCanvasElement,
  lines: Array<{from: Point, to: Point}>,
  timestamp: number
) {
  const ctx = canvas.getContext('2d');
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  
  lines.forEach(line => {
    // 计算虚线偏移量，创建流动效果
    const dashOffset = (timestamp / 20) % 20;
    
    ctx.setLineDash([10, 10]);
    ctx.lineDashOffset = -dashOffset;
    ctx.strokeStyle = '#3b82f6';
    ctx.lineWidth = 2;
    
    ctx.beginPath();
    ctx.moveTo(line.from.x, line.from.y);
    ctx.lineTo(line.to.x, line.to.y);
    ctx.stroke();
    
    // 可选：添加移动的圆点
    const progress = (timestamp / 2000) % 1;
    const dotX = line.from.x + (line.to.x - line.from.x) * progress;
    const dotY = line.from.y + (line.to.y - line.from.y) * progress;
    
    ctx.fillStyle = '#3b82f6';
    ctx.beginPath();
    ctx.arc(dotX, dotY, 4, 0, Math.PI * 2);
    ctx.fill();
  });
  
  requestAnimationFrame((ts) => animateFlowingLines(canvas, lines, ts));
}
```

---

## 开发优先级

### Phase 1 - MVP（最小可用版本）

1. ✅ 搭建基于 Excalidraw 的 React + TypeScript 项目
2. ✅ 集成 Excalidraw 基础画布
3. ✅ 创建自定义工具栏按钮，用于添加"结构体容器"
4. ✅ 使用 Excalidraw 的 rectangle 元素 + customData 存储结构体数据
5. ✅ 实现基础的结构体容器 UI（仅显示标题和字段列表）

### Phase 2 - 交互功能

6. ✅ 在画布上叠加自定义 React 组件，实现视图切换 UI
7. ✅ 实现左滑/右滑切换视图功能
8. ✅ 实现字段/方法的展开折叠功能
9. ✅ 解决位置同步问题（处理缩放、平移、拖拽）
10. ✅ 状态持久化（保存和加载自定义数据）

### Phase 3 - 动画效果

11. ✅ 创建独立的 Canvas 动画层
12. ✅ 实现连线的流动动画效果
13. ✅ 性能优化（大量元素时的渲染优化）

### Phase 4 - 高级功能（可选）

14. 代码解析功能（从代码文件自动生成图表）
15. 导出功能增强（导出为图片、PDF）
16. 主题定制
17. 协作功能

---

## 关键技术挑战与解决方案

### 挑战 1：位置同步

**问题**：Excalidraw 元素和叠加的 React 组件需要位置同步，特别是在缩放、平移时。

**解决方案**：
```typescript
function calculatePosition(
  element: ExcalidrawElement,
  appState: AppState
) {
  const { zoom, scrollX, scrollY } = appState;
  
  return {
    x: element.x * zoom.value + scrollX,
    y: element.y * zoom.value + scrollY,
    width: element.width * zoom.value,
    height: element.height * zoom.value,
  };
}
```

### 挑战 2：事件处理冲突

**问题**：叠加组件可能阻止 Excalidraw 的事件处理。

**解决方案**：
- 使用 `pointer-events: none` 让事件穿透
- 在需要交互的区域动态设置 `pointer-events: auto`
- 正确处理事件冒泡

### 挑战 3：性能优化

**问题**：大量自定义组件和动画可能导致性能问题。

**解决方案**：
- 使用 React.memo 优化组件渲染
- 虚拟化长列表（如字段、方法列表）
- 动画使用 requestAnimationFrame 并控制帧率
- Canvas 动画避免不必要的清除和重绘

---

## 项目初始化命令

```bash
# 创建项目目录
mkdir code-visualizer
cd code-visualizer

# 使用 Vite 初始化项目
npm create vite@latest . -- --template react-ts

# 安装依赖
npm install

# 安装 Excalidraw
npm install @excalidraw/excalidraw

# 启动开发服务器
npm run dev
```

---

## 评估标准

在完成第一阶段后，需要评估以下问题以决定是否需要 fork Excalidraw：

### ✅ 如果以下情况良好，继续使用 npm 包方案：
- 位置同步准确且流畅
- 交互响应及时
- 性能可接受（60fps）
- 代码复杂度可控

### ⚠️ 如果遇到以下问题，考虑 fork 方案：
- 位置同步频繁出错或需要大量 hack
- 事件处理冲突严重
- 性能无法优化到可接受水平
- 需要深度修改 Excalidraw 的渲染逻辑

---

## 期望输出

一个可运行的原型应用，包括：

1. ✅ 完整的项目结构和配置
2. ✅ 基础的 Excalidraw 画布集成
3. ✅ 能够通过工具栏添加自定义结构体容器
4. ✅ 容器支持左右滑动切换视图（字段、方法、描述）
5. ✅ 字段和方法列表支持展开折叠
6. ✅ 连线具有流动动画效果
7. ✅ 流畅的用户体验（无明显卡顿）
8. ✅ 清晰的代码结构和注释

---

## 开发指南

### 建议的文件结构

```
code-visualizer/
├── src/
│   ├── components/
│   │   ├── Excalidraw/
│   │   │   ├── ExcalidrawWrapper.tsx       # Excalidraw 集成
│   │   │   └── CustomToolbar.tsx           # 自定义工具栏
│   │   ├── StructBox/
│   │   │   ├── StructBoxContainer.tsx      # 容器主组件
│   │   │   ├── FieldsView.tsx              # 字段视图
│   │   │   ├── MethodsView.tsx             # 方法视图
│   │   │   └── DescriptionView.tsx         # 描述视图
│   │   └── Animation/
│   │       └── FlowingLines.tsx            # 连线动画组件
│   ├── hooks/
│   │   ├── useExcalidrawSync.ts            # 位置同步 hook
│   │   └── useAnimation.ts                 # 动画控制 hook
│   ├── types/
│   │   └── index.ts                        # TypeScript 类型定义
│   ├── utils/
│   │   ├── position.ts                     # 位置计算工具
│   │   └── storage.ts                      # 数据持久化
│   ├── App.tsx
│   └── main.tsx
├── package.json
└── vite.config.ts
```

### 编码规范

- 使用 TypeScript 进行类型安全
- 组件使用函数式组件 + Hooks
- 及时添加注释说明复杂逻辑
- 性能关键部分使用 React.memo / useMemo / useCallback
- 错误处理和边界情况考虑周全

---

## 开始开发

现在请基于以上需求开始开发，从 Phase 1 开始逐步实现。

**重要提醒**：
- 优先完成核心功能，不要过早优化
- 遇到技术难题及时记录，评估是否需要调整方案
- 保持代码简洁可维护
- 定期测试性能和用户体验

有任何技术问题或需要澄清的地方请随时询问！
