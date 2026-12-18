# AI 生成可交互 HTML 原型实战知识库

> 面向产品经理的 AI 原型设计方法论、可复用提示词库、验收清单与实战案例沉淀。

## 一句话核心总结

用 AI 直接生成可交互的 HTML 原型，核心价值不是**「让 AI 替你做产品设计」**，而是将从**「脑中想法」到「可点击 Demo」**的周期从几天压缩到几十分钟，让产品、研发与业务方更早进入真实交互验证。

---

## 核心 5 步工作流速览

```mermaid
flowchart LR
    S1["1. 需求收敛：先出结构大纲"] --> S2["2. 设定规范：单文件与可交互"]
    S2 --> S3["3. 核心骨架：主流程 3~5 页"]
    S3 --> S4["4. 多轮微调：每次改 1~2 点"]
    S4 --> S5["5. 评审交付：在线分享与衔接"]
```

---

## 仓库目录导航

| 目录 / 文件 | 定位 | 什么时候打开它 |
| :--- | :--- | :--- |
| [docs/ai-html-prototype-guide.md](./docs/ai-html-prototype-guide.md) | **完整实战指南** | 系统学习适用边界、5 步工作流、工具选型、零代码运行与 F12 排障、避坑指南 |
| [prompts/01-requirement-outline.md](./prompts/01-requirement-outline.md) | **Step 1：需求收敛提示词** | 手头只有零散口述/会议纪要，想先让 AI 整理页面结构大纲时 |
| [prompts/02-main-prototype-template.md](./prompts/02-main-prototype-template.md) | **Step 2：主生成提示词模板** | 结构确认完毕，填空一键生成首版可交互单文件 HTML 原型时 |
| [prompts/03-iteration-and-debug.md](./prompts/03-iteration-and-debug.md) | **Step 4：微调与排障指令集** | 局部改交互/调布局/换数据、F12 报错自修、断网内网版改写时 |
| [checklists/prototype-checklists.md](./checklists/prototype-checklists.md) | **输入与评审双清单** | 写提示词前查漏补缺（5+1 输入），评审发群前把关质量（6 项验收） |
| [examples/inspection-demo/case-study.md](./examples/inspection-demo/case-study.md) | **实战案例复盘 #01** | 查看「变电设备巡检工单后台」从零散需求到 3 轮微调的全过程 |
| [examples/inspection-demo/index.html](./examples/inspection-demo/index.html) | **可运行成品 Demo #01** | 下载双击打开，或开启 GitHub Pages 后在线点击体验 |
| [CHANGELOG.md](./CHANGELOG.md) | **实践与复盘日志** | 持续记录每次新增原型案例、提示词迭代与方法论沉淀 |

---

## 工具选型速查

| 阶段 / 诉求 | 推荐工具 | 一句话理由 |
| :--- | :--- | :--- |
| 单页 / 3~5 页快速验证 | Gemini、Claude、DeepSeek | 零门槛，自带实时预览画布 |
| 复杂中后台 / 持续多轮迭代 | Cursor、Windsurf、Antigravity | 本地文件管理 + 精准局部修改不易崩 |
| 追求高 UI 颜值 / 回流设计稿 | v0.dev、Bolt.new、墨刀 AI、Figma (`HTML.to.design`) | 视觉完成度高，便于衔接团队设计生态 |

---

## 实战案例索引

| 编号 | 案例名称 | 业务类型 | 复盘文档 | 成品源码 | 在线体验（开启 Pages 后） |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 01 | 变电设备巡检工单管理后台 | PC 端 B 端后台（列表 + 抽屉 + 新建联动 + 边界态切换） | [查看复盘](./examples/inspection-demo/case-study.md) | [index.html](./examples/inspection-demo/index.html) | [在线演示](https://yinyin-hai.github.io/ai-html-prototype-playbook/examples/inspection-demo/) |

> **如何开启在线演示链接（GitHub Pages）**  
> 进入本仓库 `Settings` → `Pages` → Branch 选择 `main` 与 `/ (root)` 并保存，1~2 分钟后即可通过 [https://yinyin-hai.github.io/ai-html-prototype-playbook/examples/inspection-demo/](https://yinyin-hai.github.io/ai-html-prototype-playbook/examples/inspection-demo/) 直接在线预览并分享给团队评审。

---

## 如何持续往这个知识库沉淀新内容

1. **新增原型案例**：在 `examples/` 下新建 `<案例英文名>/` 目录，放入 `index.html` 与 `case-study.md`，并在上方「实战案例索引」追加一行；
2. **优化提示词**：把实战中好用的新句式直接沉淀到 `prompts/` 对应文件中；
3. **定期复盘**：每次完成一个真实需求原型评审，在 [CHANGELOG.md](./CHANGELOG.md) 记下 2~3 条踩坑或提效心得。
