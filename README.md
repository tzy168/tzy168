# Hi, 我是 tzy168 👋

前端出身，现在做 **Agent 的工程化落地**：把模型的能力，变成可复用、可授权、可审计的工具。

> **LLM + Harness = Agent**  
> 我最关心的是 Harness 这一层 —— 工具怎么被创建、治理、组合、留痕，以及怎么让 Agent 真正跑进日常开发流程。

---

## 🔭 精选项目

| 项目                                                                   | 做什么                                                                                                                            | 关键实现                                                                 |
| -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------- |
| [toolforge](https://github.com/tzy168/toolforge)                     | **以工具为中心的桌面 Agent 运行时**。不预置能力清单：缺能力时现场 `create_tool`，过规格校验、依赖闸门与自带用例后入库，并在同一个循环里立刻用上                                           | TypeScript / Electron / Node ≥20，最小权限 + 统一执行闸门 + JSONL 审计，Apache-2.0 |
| [git-agent-toolkit](https://github.com/tzy168/git-agent-toolkit)     | **DeepSeek 驱动的 Git 工作流 CLI**。`commit` `weekly` `review` `test-plan` `impact` `pr-desc` `spec` `ask` 八条命令，从 diff 生成 Markdown 报告 | TypeScript / Node ≥22，三点 diff，统计数字取自 git 事实而非模型口算，MIT                |
| [site-craft](https://github.com/tzy168/site-craft)                   | **给「让 AI 做网站」补上输入的 Agent Skill**。内容简报 → 设计 token → 选型 → 生成 → 审查 → 交付六步工序，附 8 大类 70 个精选资源                                       | 可装入 Claude Code / DeepSeek Harness，Node 18+ 无依赖脚本，MIT                |
| [git-ai-review](https://github.com/tzy168/git-ai-review)             | **VS Code 扩展**：选基准分支与当前分支做 diff，分块调用 DeepSeek，生成结构化 Markdown 代码审查报告                                                            | diff 自动分块、中英报告、报告落盘并自动打开                                             |
| [A\_Gen\_API](https://github.com/tzy168/A_Gen_API)                   | **Swagger → service 代码生成插件**：多信源、按 Controller 分组勾选，增量更新而不破坏已生成文件                                                               | VS Code Extension API，含生成逻辑单元测试                                      |
| [dsh-web-theme-packs](https://github.com/tzy168/dsh-web-theme-packs) | **DeepSeek Harness 的 Web 主题包插件**：放入含 `theme.json` 的目录即注册 `--dsw-*` token，多包并存、设置页切换                                            | 出站插件（out-of-tree plugin），中英文档                                        |

**在研读的开源项目**（fork，非本人作品）：  
[deepseek-harness](https://github.com/tzy168/deepseek-harness)（DeepSeek 官方 Harness，"everything is a plugin"）· [Web3HOT](https://github.com/tzy168/Web3HOT)（AIHOT 热点站框架，[线上站](https://aihot.news)）

---

## 🛠 技术栈

- **前端 / 桌面**：React、TypeScript、JavaScript、Next.js、Electron、VS Code Extension API
- **后端 / 运行时**：Node.js、Python、FastAPI、NestJS
- **Agent**：Agent Loop、Function Calling / Tool Use、MCP、Agent Skills、Harness 设计、RAG、Human-in-the-Loop、LangChain、LangGraph

---

## 🧭 我在做什么

- **Agent 运行时** → `toolforge`：让能力可以被持续积累、组合与治理
- **Agent 工程化工具链** → `git-agent-toolkit` / `git-ai-review` / `A_Gen_API`：把 Agent 塞进 commit、review、接口生成这些真实工作流
- **Skills 与插件生态** → `site-craft` / `dsh-web-theme-packs`：把方法论写成 Agent 可加载、人类可复用的资产

欢迎协作、代码审查与技术讨论：Issue / PR / Discussions 均可。

---

## 📂 更多

- [HTML\_Note](https://github.com/tzy168/HTML_Note) — GitHub Pages 驱动的 HTML 笔记导航（[在线](https://tzy168.github.io/HTML_Note/)）
- [analysis](https://github.com/tzy168/analysis) — 数据采集 → LLM 分析 → 飞书推送的每日定时任务（Python + GitHub Actions）
- [my-pet](https://github.com/tzy168/my-pet) — 早期全栈项目：Next.js + Solidity + IPFS 的区块链宠物管理系统
- 全部仓库见 [个人页](https://github.com/tzy168?tab=repositories)

---

## 📫 联系方式

|   |   |
| - | - |

- 邮箱：<3265577395@qq.com> | <ntanziyueb@gmail.com>
- GitHub：<https://github.com/tzy168>

感谢访问，觉得有用欢迎 Star ⭐
