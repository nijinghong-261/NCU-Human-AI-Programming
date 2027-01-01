# 任务四：ReAct 闭环自愈排错记录

- **实验者**：倪菁鸿（学号 5702126020，材料科学与工程 261 班）
- **演练素材**：`第5周实验素材.zip → starter_code/03_buggy_practice/index.html`
- **对照基线**：`starter_code/04_fixed_solution/index.html`

---

## 1. 故障复现（Observation / 证据采集）

- 操作：双击打开 `03_buggy_practice/index.html`，按 `F12` 打开 DevTools → Console，点击「重置摆动 (点击报错)」按钮。
- 实际现象：摆球未复位到 45° 初始状态，控制台抛出红色报错。
- 控制台堆栈证据：

```text
Uncaught ReferenceError: resetAnimation is not defined
    at HTMLButtonElement.onclick (index.html:168:46)
```

> 指导书范例中的同类堆栈：`Uncaught ReferenceError: resetAnimation is not defined at HTMLButtonElement.onclick (index.html:68:15)`。

## 2. 四段式自愈 Prompt（Thought + Action）

```text
【角色】你是一位精通 JavaScript 作用域与运行时排错的 Debug 专家。
【修复目标】修复单摆模拟器点击“重置”按钮时的运行时未定义报错。
【报错证据】
实际现象：点击重置按钮后单摆未能复位初始状态（功能失效），控制台抛出红字报错；
控制台堆栈：Uncaught ReferenceError: resetAnimation is not defined at HTMLButtonElement.onclick (index.html:168:46)
【验收标准】进行 Reflection 根因定位并修复函数作用域与事件绑定，刷新后控制台 0 报错且功能恢复正常。
```

## 3. 根因定位（Reflection）

故障页面第 168 行按钮绑定的是 `onclick="resetAnimation()"`，但脚本中实际定义的重置函数名为 `resetSimulationState()`（第 214 行）。两者名称不一致，导致按钮点击时在当前全局作用域中找不到 `resetAnimation`，触发 `ReferenceError`。这属于**事件绑定名与函数声明名不匹配的作用域/命名不一致问题**，而非物理公式本身错误。

## 4. 外科手术式修复（Action）

仅统一事件绑定与函数声明，不重写 Canvas 渲染与物理循环：

- 将重置函数声明为全局 `function resetAnimation()`，负责将 `angle = Math.PI / 4`、`angularVelocity = 0.0`、`angularAcceleration = 0.0`；
- 按钮保留 `onclick="resetAnimation()"`；
- 最终交付的 `index.html` 已采用该修复基线。

## 5. 验收结果（Observation / 闭环确认）

- [x] 刷新页面后 F12 Console 无红色报错（0 报错）；
- [x] 点击「重置摆动」后摆球精准回到 45°、角速度归零；
- [x] 拖动摆长 / 重力 / 阻尼滑块即时响应，阻尼自然衰减；
- [x] 已通过 `git commit -am "fix: resolve reset button runtime error"` 锁定自愈基线。
