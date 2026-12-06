# ai-agents-learning

我的 AI Agent / 大模型应用学习仓库：跟练《AI 智能体实战速成指南》的**笔记 + 练习代码 + 小项目**。

配套的整体求职计划在 [J20210_8周执行计划_可落地版.md](file:///d:/学习/J20210_8周执行计划_可落地版.md)，本仓库对应其中的 **阶段三（W5–W6）：AI 应用工程**。

---

## 目录结构

```
ai-agents-learning/
├── reference/    教程正文快照（第三方内容，见下方来源与许可）
├── notes/        我的章节笔记，一章一个文件，如 notes/ch17-tools.md
├── practice/     跟练代码，按章建子目录，如 practice/ch17-fc/
└── projects/     我自己做的小项目（RAG 问答服务、ReAct Agent 等）
```

## 教程来源与许可

| 项目 | 内容 |
|---|---|
| 上游仓库 | https://github.com/didilili/ai-agents-from-zero |
| 快照版本 | `fe3981812b959f4b0d17b04accff140ba39ed261`（main，2026-12-06 拉取） |
| 许可证 | MIT，原文见 [reference/LICENSE](reference/LICENSE) |
| 本仓库包含 | 49 个 `.md` 正文 + `LICENSE`（约 1.9 MB） |
| 本仓库不包含 | `images/`（约 509 MB）、`案例与源码-4-微调/`（约 41 MB）、`translations/` |

**为什么没有图片**：图片占 509 MB，提交会让仓库克隆极慢。完整副本（含图）保存在本地
`D:\学习\reference\ai-agents-from-zero-full\`。因此 `reference/` 里的 md 在 GitHub 上会**显示裂图**，
正常阅读请用下面的本地预览方式。

### 本地预览（像翻书一样看）

```powershell
cd "D:\学习\reference\ai-agents-from-zero-full"
python -m http.server 8000
# 浏览器打开 http://localhost:8000
```

> 不要直接双击 `index.html`：它是 docsify，靠 JS 去 fetch 每个 md，`file://` 下会被浏览器拦成白屏。

## 我自己的学习进度

按 8 周计划的顺序挑着读，**不按 1→32 章节顺序**。打勾代表读完 + 写了笔记 + 跑过代码。

| 章节 | 对应计划 | 笔记 | 状态 |
|---|---|---|---|
| `1-1-大模型认知与工程概览.md` | W5 前置（30min 速读） | | ☐ |
| `1-2-提示词工程基础.md` | D31 Prompt | | ☐ |
| `17-Tools工具调用.md` | D33 Function Calling | | ☐ |
| `18-向量数据库与Embedding实战.md` | D36 FAISS | | ☐ |
| `19-RAG检索增强生成.md` | D37 引用溯源 | | ☐ |
| `20-MCP模型上下文协议.md` | W5 了解（30min） | | ☐ |
| `21-Agent智能体.md` | D38 ReAct | | ☐ |
| `2-RAG-搭建企业私有&个人知识库.md` | D35–D40 参考实现 | | ☐ |
| `15-LCEL与链式调用.md` / `16-记忆与对话历史` | D34 上下文裁剪 | | ☐ |
| `22~26 LangGraph` 系列 | 选看，非必须 | | ☐ |
| `AI智能体与大模型应用开发面试题库.md` | **D50 直接当题库用** | | ☐ |
| `28~33 微调` 系列 | 本轮跳过（无 GPU，非 JD 重点） | | — |

## 笔记规范

- 一个章节一个文件：`notes/ch<编号>-<简短主题>.md`，例如 `notes/ch17-tools.md`
- 每个笔记固定四段：**讲了什么（3 行）→ 我自己跑的代码 → 卡点 → 和我的项目怎么结合**
- 练习代码放 `practice/ch<编号>-<主题>/`，每个目录要有能直接跑的 `README.md`（怎么装依赖、怎么运行）

## 声明

`reference/` 目录内容版权归原作者，遵循 MIT 许可证；本仓库仅用于个人学习记录，不用于商业用途。
