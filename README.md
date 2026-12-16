# De-AI Refactor

> Agent skill for auditing and refactoring AI-generated software (Web apps, desktop GUIs, CLIs, APIs, and documentation): remove "AI flavor", strip defensive UX friction, simplify overengineered abstractions, and polish runtime delivery.

把“能跑但充满 AI 腔调、防御性卡控和套娃结构”的原型，改造成**人类一眼能懂、操作符合直觉、真安全而不添乱**的产品。

## 解决什么问题

- **黑话、免责小字与模板化文档**：去掉晦涩术语、满屏说教小字和“方法论直接当标题”的 README，换成“动作 + 对象”的人话表达。
- **演示噪音与杂乱入口**：砍掉无实操意义的模拟页、负例展示和重复按钮，改为「干净入口页 → 有序线性工作流」。
- **过度防御与套娃抽象**：保留安全/权限/完整性真底线，删掉单实现套娃抽象与假防御摩擦（先校验再替换、切换确认可回滚、宽容脏输入、智能路由与记忆目录）。
- **冷启动与交付体验**：按栈优化（Web 首屏懒加载、桌面无控制台黑框与目录直启、CLI 合理默认与明确报错），并用闭环测试与实渲染验真。

## 6 阶段重构流程

1. **Phase 0（先分清真底线与假防御）**：保留安全边界、完整性校验与外部协议契约，标出纯添乱的摩擦与套娃抽象。
2. **Phase 1（精简界面与主流程）**：删除展示型噪音与重复控件，分离入口页与线性工作流，保证数据与视觉严格对齐。
3. **Phase 2（去 AI 味文案与自解释 UI/文档）**：人话命名、状态如实展示、减少小字壁垒、自然组织 README。
4. **Phase 3（消除过度防御与代码摩擦）**：直连/少中转、先校验后替换、保护性回滚、智能路由、宽容真实脏输入、扁平化单实现抽象。
5. **Phase 4（运行时与交付打磨）**：重库与页面按需加载，针对 Web / 桌面 / CLI 做对应发布形态优化。
6. **Phase 5（闭环验证）**：真底线测试 + 脏输入容错 + 真实 UI 视觉巡检 + 实体构建产物实测。

详细对照表见 [references/audit-checklist.md](references/audit-checklist.md)。

## 目录结构

```text
de-ai-refactor/
├── SKILL.md                      # 通用 6 阶段重构指南
├── references/
│   └── audit-checklist.md        # 文案 / UI / 交互防御 / 代码结构 / 平台交付排查清单
├── README.md
└── LICENSE
```

## 安装与使用

### 方式一：通过 Skills CLI 安装

```bash
npx skills add epstomai/de-ai-refactor
```

### 方式二：手动克隆到全局 Skills 目录

Antigravity 全局目录：

```bash
git clone https://github.com/epstomai/de-ai-refactor.git ~/.gemini/config/skills/de-ai-refactor
```

通用 `.agents` / Claude Code 目录：

```bash
git clone https://github.com/epstomai/de-ai-refactor.git ~/.agents/skills/de-ai-refactor
```

安装后在任意技术栈项目中直接提出需求即可触发：

> 按 `de-ai-refactor` 全面审查并重构这个项目：去掉 AI 味、过度工程和反直觉限制，梳理好主流程并完成验证。
