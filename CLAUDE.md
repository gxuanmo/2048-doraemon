# 2048 · 哆啦A梦 (3D)

单文件 HTML 网页游戏，Three.js 3D 渲染，哆啦A梦主题。

## 技术栈

- **运行时**：纯静态 HTML，浏览器直接打开 `index.html`
- **3D 渲染**：Three.js 0.170（CDN importmap 加载，无构建步骤）
- **文字清晰度**：DOM 叠层方案 — Three.js 渲染 3D 棋盘 + tile，名字/数值用 DOM `div` 投影叠加，保证任何视角下文字矢量清晰
- **动画**：requestAnimationFrame 驱动，lerp 平滑移动，easeOutBack 生成弹入，sine bump 合并反馈
- **存储**：localStorage（`safeGet`/`safeSet` 已 try-catch 包裹）
- **无依赖**：不需要 npm install / build / server

## 怎么运行

直接在浏览器打开 `index.html`。Three.js 从 unpkg CDN 加载，首次访问需要网络。

## 项目结构

```
2048/
├── index.html    # 全部代码：CSS + HTML + JS（~1460 行）
├── README.md
└── CLAUDE.md
```

## 代码架构

`index.html` 内 JS 按编号 section 分隔：

| Section | 内容 |
|---------|------|
| 1 | 11 个角色 SVG 定义（铜锣烧 → 飞天小叮当） |
| 2 | 等级配置 TIERS 数组 |
| 3 | 颜色工具 shadeRgb / tierColor |
| 4 | SVG → CanvasTexture 纹理生成 |
| 5 | 安全存储 safeGet / safeSet / migrateState |
| 6 | 游戏状态与逻辑（move / spawnRandom / isGameOver / undo / 快照持久化） |
| 7 | DOM 引用 + 图例 + Overlay |
| 8 | Three.js 场景（Scene / Camera / Renderer / 灯光 / 棋盘几何体） |
| 9 | 渲染桥接 render() — 游戏状态 → Three.js mesh / DOM value overlay |
| 10 | 动画循环 tick() — lerp 移动 + spawn/merge 动画 |
| 11 | 自适应 resize（ResizeObserver） |
| 12 | 输入（键盘方向键/WASD/Z 悔棋 + 触摸滑动手势） |
| 13 | 启动 init() — 贴图预加载 → 恢复存档 → 开始渲染 |

## 关键设计决策

- **DOM 叠层而非 Canvas 文字**：`syncValueOverlay()` 每帧把 3D 坐标投影到屏幕，用 DOM 渲染名字和数值。Three.js CanvasTexture 在小字号下会模糊，DOM 永远清晰。
- **共享几何体**：所有 tile 共用同一个 `BoxGeometry`，材质按 tier 各自创建（6 面不同颜色模拟光照）。
- **Ghost 系统**：合并时源 tile mesh 保留 230ms 滑向目标位置，然后删除。已在目标位置的源 tile 直接清理不创建 ghost（避免与 merger mesh 重叠）。
- **`isValidState()` 防御性校验**：从 localStorage 恢复时校验 board 维度、tile 属性类型/范围、score 和 nextTileId 合法性。
- **`reduceMotion` 动态监听**：`const` → `let` + `matchMedia.addEventListener('change')`，运行时可响应系统偏好变化。
- **存档迁移**：`migrateState()` 检测 2D 版旧 key `state-2048-doraemon`，有数据时自动迁移到新 key。

## 红线

- **不要给这个项目加构建工具**（webpack/vite 等）。它是单文件 HTML，保持零依赖。
- **不要改 localStorage key** — `state-2048-doraemon-3d` 和 `best-2048-doraemon` 已固定。
- **不要移除 CDN importmap** — Three.js 通过 unpkg 加载，没有 fallback 是已知取舍。
- **CSS 变量**（`:root` 里的 `--bg` 等）是设计系统的基础，改颜色只改变量。
- **`move()` 的游戏逻辑不要动** — 它跟 2D 版完全一致，已经过充分验证。

## 已知问题

- **无自动化测试**：核心逻辑（move、isGameOver、undo、isValidState）是纯函数但零覆盖。加测试时建议从 `move()` 的合并逻辑开始。
- **codex review 配额**：上次耗尽于 2026-06-01 09:57 恢复。
- **CDN 单点**：unpkg 挂了游戏白屏。对于 demo 可接受。
