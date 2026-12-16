# De-AI Refactor

> Agent skill for auditing and refactoring AI-generated desktop apps, CLIs, and docs: remove "AI flavor", strip defensive UX friction, and harden startup and packaging.

把“能跑但像 AI 写的实验室原型”改造成**人能看懂、符合直觉、真安全而不添乱**的工具软件。

## 解决什么问题

- **黑话与说教小字泛滥**：把“暗态 / 证据链 / 闭环推演”等术语翻成直白的动作与对象，去掉满屏免责小字与模板化文档标题。
- **演示页喧宾夺主**：砍掉无实操意义的模拟页、负例展示按钮和首屏重复按钮，改用「干净落地页 → 线性编号工作流」。
- **过度防御与反直觉交互**：解除虚假离线隔离，改成先校验新输入再替换旧结果、危险操作先确认且可回滚、支持智能拖拽路由，以及容忍真实仪器的零漂与脏 CSV。
- **桌面冷启动慢与打包踩坑**：重型库与页面懒加载，Windows 无控制台弹窗（`.pyw` + `FreeConsole` + `PE Subsystem == 2`），`onedir` 打包与隐式依赖显式兜底。

## 工作流程（6 阶段）

1. **Phase 0（先分清真底线与假防御）**：保留硬件安全联锁、CRC/双读校验、数学约束与协议标识符；把纯增加操作摩擦的限制列为清理对象。
2. **Phase 1（精简落地页与工作流）**：入口页只留核心入口，工作区按操作顺序线性编号，自定义绘图与数据共用坐标变换。
3. **Phase 2（去 AI 味文案与自解释 UI）**：动词+对象命名，状态如实反映连接模式，文档按读者路径自然分段。
4. **Phase 3（消除过度防御与卡控）**：自动识别唯一设备、先校验后替换、记忆目录、智能拖拽、容错脏 CSV 与空筛选自动回退。
5. **Phase 4（冷启动与打包收口）**：按需导入、零控制台启动、`onedir` 目录模式与隐藏依赖补全。
6. **Phase 5（闭环验证）**：离线自检、端到端实测、视觉截图巡检、实体可执行包同步冷热启动实测。

详细对照表见 [references/audit-checklist.md](references/audit-checklist.md)。

## 目录结构

```text
de-ai-refactor/
├── SKILL.md                      # 6 阶段执行指南
├── references/
│   └── audit-checklist.md        # 文案 / UI / 防御摩擦 / 打包反模式对照表与命令模板
├── README.md
└── LICENSE
```

## 安装与使用

### 方式一：通过 Skills CLI 安装

```bash
npx skills add epstomai/de-ai-refactor
```

### 方式二：手动克隆到全局 Skills 目录

Antigravity 全局目录（Windows / macOS / Linux）：

```bash
git clone https://github.com/epstomai/de-ai-refactor.git ~/.gemini/config/skills/de-ai-refactor
```

或 Claude Code / 通用 `.agents` 目录：

```bash
git clone https://github.com/epstomai/de-ai-refactor.git ~/.agents/skills/de-ai-refactor
```

安装后在对话中直接要求 Agent：

> 按 `de-ai-refactor` 审查并重构这个项目：去掉 AI 味与过度防御，把工作流和交互改直观，并验证打包。
