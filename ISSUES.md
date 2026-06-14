# 🐛 贪吃蛇项目 — 已知问题清单

> 本文档记录对 `snake-game` 项目代码审查后发现的 Bug、潜在问题及改进建议。

---

## 🔴 严重 Bug

### 1. `animationLoop` 永不停止，造成 CPU 资源浪费

**文件**: `index.html` (第 613–621 行)

**问题描述**:  
`animationLoop()` 使用 `requestAnimationFrame` 递归调用自身，但在游戏结束后 (`isGameOver = true`) 从未调用 `cancelAnimationFrame(animFrame)` 来停止循环。即使游戏已经结束，动画循环仍在持续运行，白白消耗 CPU 资源。

**当前代码**:
```javascript
function animationLoop() {
    if (!isGameOver && ((isRunning && !isPaused && particles.length > 0) || specialFood)) {
        draw();
    }
    if (!isGameOver && isRunning && !isPaused) {
        updateParticles();
    }
    animFrame = requestAnimationFrame(animationLoop); // 永远不停止！
}
```

**建议修复**:  
在 `endGame()` 中添加 `cancelAnimationFrame(animFrame)`。

---

### 2. 游戏结束后空格键无法重新开始

**文件**: `index.html` (第 692–696 行)

**问题描述**:  
空格键的事件处理逻辑存在缺陷：
- 当 `isGameOver = true` 时，按空格既不满足 `!isRunning && !isGameOver`（不会触发 `startGame()`），`pauseGame()` 内部也因为 `isGameOver` 而直接 `return`。

用户期望在游戏结束后按空格能够重新开始，但目前只能通过点击"开始游戏"按钮。

**当前代码**:
```javascript
case ' ':
    e.preventDefault();
    if (!isRunning && !isGameOver) startGame();
    else pauseGame();
    break;
```

**建议修复**:
```javascript
case ' ':
    e.preventDefault();
    if (isGameOver) { startGame(); }
    else if (!isRunning) { startGame(); }
    else { pauseGame(); }
    break;
```

---

## 🟡 中等优先级问题

### 3. 触摸事件未阻止默认行为，移动端可能误触发页面滚动

**文件**: `index.html` (第 712–726 行)

**问题描述**:  
`touchstart` 和 `touchend` 事件监听器没有调用 `e.preventDefault()`。在移动端浏览器上，触屏滑动操作可能同时触发页面滚动、缩放等默认行为，影响游戏体验。

此外，`touchstart` 设置了 `{ passive: true }`，这意味着 `preventDefault()` 在其中无效，需要移除这个选项。

**建议修复**:  
将 `touchstart` 的 `{ passive: true }` 改为 `{ passive: false }`，并在 `touchend` 中调用 `e.preventDefault()`。

---

### 4. 暂停期间方向键会改变 `nextDirection`

**文件**: `index.html` (第 654–661 行)

**问题描述**:  
`changeDirection()` 函数只检查 `!isRunning || isPaused || isGameOver` 后直接返回。但在键盘事件处理中（第 664–698 行），方向键在游戏未运行时也会触发 `startGame()`，然后再调用 `changeDirection()`。

当游戏处于暂停状态 (`isPaused = true`) 时，玩家按方向键不会调用 `changeDirection()`（因为函数开头就 return 了），这部分是正确的。但如果在游戏未开始时（`!isRunning`），按方向键会触发 `startGame()` 然后立即 `changeDirection()`，导致游戏在开始瞬间就改变了方向。虽然当前默认方向是向右 `{x:1, y:0}`，如果用户按左箭头开始游戏，蛇会先被设为向右（startGame 中 scheduleNextTick 使用的是旧的 direction），然后 nextDirection 被设置为向左，第一个 tick 时蛇就会向左移动。这可能不是预期行为。

**建议修复**:  
统一在 `changeDirection()` 中处理启动逻辑，或在事件处理中分离"开始游戏"和"改变方向"的触发条件。

---

### 5. 移动端方向按钮在游戏未运行时仍可操作

**文件**: `index.html` (第 705–708 行)

**问题描述**:  
移动端虚拟方向按钮直接绑定 `changeDirection()`，没有检查游戏状态。虽然 `changeDirection()` 内部有状态检查，但点击按钮不会像键盘方向键那样自动启动游戏，用户体验不一致。

**建议修复**:  
为移动端按钮添加自动启动游戏的逻辑，与键盘操作保持一致。

---

## 🟢 改进建议

### 6. `getRandomCell()` 在大蛇场景下的性能问题

**文件**: `index.html` (第 287–298 行)

**问题描述**:  
当蛇身较长时（接近 400 格），`getRandomCell()` 每次都遍历全部 400 个单元格，构建空闲列表。在最坏情况下（蛇长 399），需要遍历 400 格、检查 399 个占用、只剩下 1 个空闲格。这种 O(n²) 的复杂度在极端情况下可能造成卡顿。

**建议修复**:  
使用 Fisher-Yates 洗牌算法预计算空闲格子，或在空闲格较少时使用随机采样 + 回退的混合策略。

---

### 7. 粒子系统颜色处理不完善

**文件**: `index.html` (第 559–564 行)

**问题描述**:  
粒子渲染代码试图同时处理 `rgb()` 格式和 `#hex` 格式的颜色：
```javascript
ctx.fillStyle = p.color.replace(')', `, ${p.life})`).replace('rgb', 'rgba');
if (p.color.startsWith('#')) {
    ctx.fillStyle = p.color;
    ctx.globalAlpha = p.life;
}
```

但 `spawnParticles()` 传入的颜色始终是 `#e94560` 或 `#f5c518`（hex 格式），因此 `replace` 那段代码永远不会执行（是死代码）。而且对于 hex 格式的颜色，使用 `globalAlpha` 会影响后续所有绘制，尽管代码在之后将 `globalAlpha` 重置为 1。

**建议修复**:  
统一颜色格式，使用 `rgba()` 或通过辅助函数将 hex 转为 rgba，移除死代码和全局状态依赖。

---

### 8. 缺少音效反馈

**文件**: `index.html`

**问题描述**:  
游戏完全静默，没有吃食物音效、死亡音效或背景音乐。README 中也将"音效与背景音乐"列为未来扩展方向，这是影响用户体验的重要因素。

**建议**:  
使用 Web Audio API 或简单的 `<audio>` 元素添加基础音效。

---

### 9. 游戏结束后移动端按钮缺少视觉反馈

**文件**: `index.html` (CSS 部分)

**问题描述**:  
移动端方向按钮只有 `:active` 伪类样式，但在游戏结束或暂停时，按钮点击无效却没有任何视觉提示（如灰色禁用态），这让用户困惑。

**建议修复**:  
在游戏非运行状态时为移动端按钮添加 `.disabled` 样式类，降低透明度并禁用点击。

---

### 10. Canvas 未适配高分屏 (Retina)

**文件**: `index.html` (第 204 行)

**问题描述**:  
Canvas 的 `width` 和 `height` 属性固定为 400×400，在 Retina/高分屏上会显得模糊。需要使用 `devicePixelRatio` 缩放 Canvas 分辨率。

**建议修复**:
```javascript
const dpr = window.devicePixelRatio || 1;
canvas.width = 400 * dpr;
canvas.height = 400 * dpr;
canvas.style.width = '400px';
canvas.style.height = '400px';
ctx.scale(dpr, dpr);
```

---

## 📊 问题统计

| 严重程度 | 数量 | 说明 |
|----------|------|------|
| 🔴 严重 Bug | 2 | 影响功能和性能 |
| 🟡 中等优先级 | 3 | 影响用户体验 |
| 🟢 改进建议 | 5 | 增强与优化 |

---

> 📅 审查日期: 2026-06-14 | 🤖 由 Claude Code 审查
