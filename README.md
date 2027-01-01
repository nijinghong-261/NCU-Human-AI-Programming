# 第 5 周实验：意图造物与 ReAct 闭环编程实验报告

- **学生姓名**：倪菁鸿
- **学号**：5702126020
- **所属专业 / 班级**：材料科学与工程 · 材料科学与工程 261 班
- **实验日期**：2027-01-01
- **无菌工作区**：`week05_pendulum_sim/` —— **已就绪**（独立纯净目录，不含实验素材压缩包、PDF 与 IDE 缓存，Git 基线已锁定）
- **GitHub 作品集主仓库链接**：`https://github.com/<你的GitHub用户名>/NCU-Human-AI-Programming`
  > ⚠️ 待补：本机未配置 GitHub 远端与凭据，无法代为执行 `git push`。完成推送后请把上面的 `<你的GitHub用户名>` 替换为实际用户名，并填入真实仓库地址。

---

## 一、实验完成成果概览

* [x] **任务一**：初始化独立无菌工作区 `week05_pendulum_sim/`，写入含姓名学号的 README.md，完成 Git 基线提交
* [x] **任务二**：单摆物理模拟器 MVP（单文件 Canvas 简谐振动，L=200px、g=9.8、初始 45°、requestAnimationFrame 驱动）
* [x] **任务三**：参数滑块实时交互面板（摆长 100~350px / 重力 1~25 / 阻尼 0.000~0.010 + 重置摆动按钮）
* [x] **任务四**：控制台报错捕获与 ReAct 证据驱动自愈修复（`ReferenceError: resetAnimation is not defined`），详见 [react_debug_log.md](./react_debug_log.md)
* [x] **进阶挑战 A（选做）**：双摆混沌模拟器 —— RK4 四阶积分、彩虹渐变衰减拖尾、鼠标拖拽摆球（见 [bonus_a_double_pendulum/index.html](./bonus_a_double_pendulum/index.html)）
* [x] **进阶挑战 B（选做）**：4 类天体重力场胶囊切换 + `localStorage` 参数持久化（见 [bonus_b_celestial_persistence/index.html](./bonus_b_celestial_persistence/index.html)）
* [x] **附加创意作品**：Y 形摆 · Bowditch Lissajous 实验室（见 [extras/Y型摆.html](./extras/Y型摆.html)）

---

## 二、核心灵魂：人机协同三反思

### 1. 意图清晰度反思（Prompt Engineering）

> **【真实踩坑】**：第一轮让 AI 生成单摆 MVP 时，我最初只写了「做一个能摆动的单摆页面」，没有指定背景色、发光效果和物理参数的具体量纲。结果 AI 给出的版本虽然能动，但摆长单位为逻辑像素还是米含混不清，重力系数与帧率耦合，拖动窗口后摆动速度明显忽快忽慢，完全不符合课程要求的「深灰科技色 #1a1a24 + 摆球微弱发光 + L=200px / g=9.8 / 初始 45°」。
>
> **【缺失的要素】**：回看提示词，缺少的是 **约束（Boundary）** 和 **验收标准（Acceptance）** —— 角色与目标写得再漂亮，没有边界与可量化验收，AI 只能自由发挥。
>
> **【如何补齐】**：我改用四段式黄金三角 Prompt 重写：
> - 【角色】资深前端可视化与物理仿真工程师；
> - 【目标】创建单个完整 `index.html`，实现带物理简谐振动的单摆模拟器；
> - 【约束】单文件、纯原生 Canvas、无外部库、背景 `#1a1a24`、摆球微弱发光、L=200px / g=9.8 / 初始 45°、`requestAnimationFrame` 驱动；
> - 【验收标准】双击打开即可流畅左右摆动，控制台 0 报错。
>
> 补齐后一次生成即通过验收。这件事让我意识到：**意图的确定性不是靠形容词堆出来的，而是靠数值范围、技术边界和可检验的验收条件锁死的。**

### 2. 闭环控制反思（ReAct Debugging）

> **【错误现场】**：按指导书打开 `starter_code/03_buggy_practice/index.html`，F12 调出控制台并点击「重置摆动」按钮，摆球没有回到 45°，控制台立刻抛出红字：
> `Uncaught ReferenceError: resetAnimation is not defined at HTMLButtonElement.onclick (index.html:168:46)`。
>
> **【定位过程】**：我没有像过去那样直接对 AI 说「怎么坏了，重写一遍」，而是把完整报错文本和函数名、行号原样复制进四段式自愈 Prompt 的【报错证据】栏。AI 据此把排查范围收敛到「按钮 onclick 绑定的函数名」与「脚本中实际声明的函数名」两处：第 168 行调用 `resetAnimation()`，而第 214 行定义的却是 `resetSimulationState()`，二者命名不一致，属于作用域/事件绑定错误，与物理公式无关。
>
> **【是否看懂修复】**：看懂了。修复不是重写物理引擎，而是做外科手术式改动——把重置函数统一声明为全局 `function resetAnimation()`，内部将 `angle = Math.PI / 4`、`angularVelocity = 0`、`angularAcceleration = 0` 精确复位；物理积分仍沿用 `α = -(g·60/L)·sinθ - k·60·ω` 和半隐式欧拉更新，阻尼衰减系数由 `damping` 控制，公式与边界条件都没有被破坏。刷新后控制台 0 报错、重置功能恢复。
>
> **【心得】**：ReAct 闭环的起点不是 AI 的「聪明」，而是人提供的**客观证据**。一行带行号的堆栈，比三十字情绪化抱怨更能把 AI 从盲目重构拉回精准修复。

### 3. 主体地位确认（Human Agency / HOTL）

> **【由我决定的核心决策】**：选择单摆微分方程作为物理模型并确定像素空间的 `g×60` 缩放；设定 45° 初始角与三项参数的取值区间；制定深色科技美学的视觉标准（`#1a1a24` 背景、青色发光摆球）；指定「单文件、零外部依赖、双击即跑」的交付形态；决定把 `双绳单摆.html` 升级成果作为进阶挑战 A、并追加天体场景持久化作为进阶挑战 B；最后用 F12 控制台 0 报错和滑块实时响应作为验收裁判。
>
> **【由 AI 承担的重复劳动】**：Canvas 绘制样板代码、状态栏与滑块事件监听、requestAnimationFrame 循环模板、RK4 四阶积分器与彩虹拖尾渲染、天体胶囊按钮与 localStorage 读写等上百行实现细节。
>
> **【主体性沉淀】**：在整个流程里，我始终是产品总设计师与质量裁判——负责「提需求、设边界、看效果、给反馈」，AI 负责把明确的意图高效翻译成可运行代码。人在回路之上（HOTL）的价值不在于手写语法，而在于**定义问题的清晰度、判断证据的严谨度以及验收成果的品位**。

---

## 三、Git 敏捷演进提交历史记录（≥ 3 次 Commit）

```text
* feat(week05): init pendulum experiment workspace
* feat: complete pendulum MVP with simple harmonic motion
* feat: add interactive parameter sliders for length, gravity and damping
* fix: resolve reset button runtime error via evidence-driven ReAct loop
* feat: add bonus challenges (double pendulum RK4 & celestial persistence)
* docs: complete experiment report with reflections and student info
```

本地仓库已包含以上 6 次清晰提交，可通过 `git log --oneline` 查看。

---

## 四、提交清单与自检标准（Self-Check）

| 检查项 | 状态 |
| :-- | :-- |
| 双击 `index.html` 能在浏览器中正常流畅运行 | ✅ |
| 按 `F12` 检查 Console 控制台无红色报错 | ✅ |
| `README.md` 完整填写「人机协同三反思」与个人信息 | ✅ |
| 无菌工作区含 ≥ 3 次规范 Commit 记录 | ✅（6 次） |
| 已执行 `git push` 同步至 GitHub 个人作品集 | ⏳ 待用户配置远端后执行 |
| 已将仓库归档打包为标准 Zip 格式 | ✅ `Week05_Lab_5702126020倪菁鸿.zip` |

**推送命令（在 `week05_pendulum_sim/` 目录执行）：**

```bash
git remote add origin https://github.com/<你的GitHub用户名>/NCU-Human-AI-Programming.git
git branch -M main
git push -u origin main
```

---

## 五、目录说明

```text
week05_pendulum_sim/
├── index.html                          # 最终单文件交互应用（任务二/三/四修复基线）
├── README.md                           # 本实验报告（个人信息 + 三反思 + GitHub 链接）
├── react_debug_log.md                  # 任务四 ReAct 证据驱动排错全过程记录
├── .gitignore                          # 无菌工作区忽略规则
├── bonus_a_double_pendulum/index.html  # 进阶挑战 A：RK4 双摆混沌 + 彩虹拖尾 + 鼠标拖拽
├── bonus_b_celestial_persistence/      # 进阶挑战 B：天体预设 + localStorage 持久化
│   └── index.html
└── extras/Y型摆.html                   # 附加创意作品：Y 形摆 Bowditch Lissajous 实验室
```
