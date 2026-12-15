# BETA 作战模式（dsh-beta-battle-mode）

一个给 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) 用的**多智能体预设**：一个指挥官统一调度，执行者负责端到端实现，审查者对照用户原始诉求做全局复核。

> **语言**：本项目面向中文社区，仅提供中文 README。

名字取自《Muv-Luv Alternative》里的 BETA —— 由 Hive 统一控制、个体没有独立意志的集群。这里借的是那个结构：**指挥权集中，执行权下放**。

它的核心不是"多派几个 agent"，而是解决多智能体最容易崩的两件事：**上下文爆炸** 和 **指挥官自己下场干活**。

## 它解决什么问题

普通长会话到几十万 token 时，压缩要靠模型把整段对话再读一遍再摘要——会话越大越贵、越容易失败，最后卡死在"要压缩才能继续，压缩又装不下"。

BETA 换了个思路：**状态不放在对话里，放在项目的两个 Markdown 文件里**。

```
.local/work_log_current.md    当前状态（每次会话必读）
.local/work_log_history.md    已归档的事件
.local/work_log_digest.md     历史要点（压缩前自动生成）
```

压缩时不再调用模型，而是**直接读这三个文件**当新的上下文：

```
context = 系统提示词 + 工具 + [current 全文 + 历史要点 + 最近一轮对话] + 新一轮
                                        ↑ 一条 checkpoint 消息
```

结果：压缩**不发起任何模型请求**——耗时与模型无关，也**不会因为"摘要请求装不下"而失败**，会话涨到多大都能压。压缩后的上下文由工作日志和最近一轮对话重建。

## 三个角色

| 角色 | 职责 |
|---|---|
| **指挥官**（Commander） | 执行 OODA 循环、设计工作包、派活、验收。**不自己动手改代码** |
| **执行者**（Executor） | 端到端完成一个工作包，交付前自查 |
| **审查者**（Reviewer / 总参谋长） | 对照用户原始诉求做全局复核，是最后防线 |

串行流水线（执行 → 全局审查 → 修正循环）替代树形指挥，避免"下游都以为上游做对了"。

## 安装

```bash
# 从 npm（发布后）
dsh plugin --profile web add dsh-beta-battle-mode

# 或直接从 GitHub
dsh plugin --profile web add github:godthrone/dsh-beta-battle-mode
```

装完 **不会改变你的默认模式**。新建会话时在模式选择里挑「BETA作战模式」即可。

## 三条硬约束（重要）

### 1. 适配范围写在 `engines.dsh` 里，版本号跟着 DSH 的 `0.x` 走

`engines.dsh` 是 `>=0.3.0-rc.2 <0.4.0`：**0.3.x 只适配 DSH 0.3.x**。装到别的宿主上，DSH 会直接拒绝加载并打印具体原因，而不是"装上了却少几个工具"。

插件运行时会**从你正在跑的 DSH 安装里加载所有 `@deepseek-ai/*` 依赖**（不是从自己的 `node_modules`），所以同一条 `0.x` 线上的小版本升级（DSH 0.3.1、0.3.5……）不需要重装插件；跨线（DSH 0.4.0）则要等对应的插件版本（0.4.x）。

API 真不兼容时，启动会报明确的错，而不是静默半残：

```
compaction: 无法初始化：@deepseek-ai/dsh-compaction-basic 0.2.1-rc.2 缺少必需方法 compactNow；
当前宿主 @deepseek-ai/dsh 0.2.1-rc.2 与该 DSH 版本不兼容，请升级/降级插件。
```

### 2. 想改，请改在你自己的 profile 层

DSH 的层叠顺序是 **bundle 层 → 你的 profile patch 层**。直接改包内文件，升级一次就没了。

正确做法：在 `~/.dsh/profiles/<你的profile>/cordis.patch.yml` 里覆盖，那一层优先级最高：

```yaml
# 例：改指挥官人格
- insert:
    - id: preset-beta-battle-mode
      name: '@deepseek-ai/dsh-agent-preset'
      config:
        - id: persona
          config:
            text: |
              ……（你自己的指挥官提示词）
```

### 3. 用「创造模式」适配，比等我们更新快

官方插件我们基本只是**引用 + 少量配置覆盖**。如果你的 DSH 版本、模型、工具链和我们的不一样，最快的路子是：

> 开一个创造模式会话，让它读 `node_modules/dsh-beta-battle-mode/cordis.patch.yml`，
> 然后按你的环境改一遍，写进你的 profile 层。

我们负责提供参考实现，适配交给你和你的 agent —— 这样我们不用追版本，你也不用等。

## 组成部分

| 文件 | 作用 |
|---|---|
| `cordis.patch.yml` | 预设定义：persona + 30 条插件声明（官方插件为主，3 条自研） |
| `lib/compaction.js` | 压缩引擎：读工作日志当 checkpoint，零模型调用 |
| `lib/goal-round-reminder.js` | goal 续轮时追加指挥官提醒 |
| `lib/user-ledger.js` | 用户原话台账：每句用户输入落到 `.local/ledger/`；提供 `ledger_search`（一天台账 + 问题交给独立模型检索）/ `ledger_show`（按引用展开原文）两个工具 |

压缩流程：

```
指挥官一轮结束（空闲）
  → 到阈值？→ 发一轮"更新工作日志 + 写历史要点"
  → 那一轮结束 → 读三个文件压缩
```

全程不在轮次中间打断，也不会和下级通知抢时间。

### 用户原话台账

裁决丢失最常见的形式不是"忘了"，是**根本没有一条可检索的记录**：原话散在对话里，一压缩就没了。

`user-ledger` 把每句用户输入落到项目的 `.local/ledger/utterances-YYYY-MM-DD.jsonl`，并按天分文件：

```json
{"time":"2026-11-18T15:44:23+08:00","sid":"e7940079","id":"...","text":"原话"}
```

只存原话，**不存"当时在问什么"**。那件事只能交给 `ledger_search` 真正读上下文去判断——
用正则猜"这句话是不是提问"，实测误报一半以上（把「已完成，1./2./3.」这种汇报判成选择题）。

两个工具：

| 工具 | 作用 |
|---|---|
| `ledger_search({query, date})` | 把某一天的全部原话 + 你的问题交给一次**独立模型调用**，返回 `#序号 — 理由`，没有就返回"没有" |
| `ledger_show({ref})` | 按引用展开原话全文 |

为什么用模型检索而不是关键词：实测中 `grep` 三次全错——用户问"提示词"，原话里写的是"10 个最有可能的节点"；用户问"时限"，原话里写的是"预算""超时"。**用词不同，但指的是同一件事。**

代价是每次检索多一次模型调用（约 4 秒）；收益是决策前能真的查到既有裁决，而不是靠记忆。

## 已知边界

- **没有 plan 模式**（指挥官做决策不需要审批门）；
- **没有 `ask_user_question` / 图表渲染**（刻意保持窄口径）；
- **不依赖任何特定技能**：persona 自带一组最小工程原则（边界 / 防呆 / 退路 / 单一真相源 / 机密 / 简单优先）；如果你有自己的开发规范技能或 `CONTRIBUTING.md`，它会优先读并遵守；
- 压缩质量取决于工作日志的质量 —— 日志写得烂，压缩后就烂。这是设计取舍，不是 bug。

## 版本

版本号与 DSH 的主次版本对齐：**BETA `0.x.y` ↔ DSH `0.x`**，最后一位各自演进、互不对应。

| BETA 版本 | 适配的 DSH | 说明 |
|---|---|---|
| 0.1.x | 0.2.x | 首个公开版本 |
| 0.2.x | 0.2.x | 提示词改为「最小功能 + 最大秩序」，减法不再以"可逆任务"为前提 |
| 0.3.0 – 0.3.2 | 0.2.x | 新增用户原话台账 + `ledger_search` / `ledger_show`；仍用 `dsh-tool-subagent-control/list-agents` 子路径 |
| **0.3.3+** | **0.3.x** | `list_agents` 并入主入口（0.3.0 删了这个子路径导出）；清掉 0.3.0 已移除的 `backgroundMode` 配置键 |

为什么 0.3.2 和 0.3.3 只差一个补丁号却换了宿主大版本：DSH 0.3.0 删掉了一个子路径导出，而 0.2.x 又没把 `list_agents` 并进主入口，同一份 patch 不可能两边都成立。我们把这条边界写进 `engines.dsh`，装错会直接报错，不会静默缺工具。

**不适配怎么办**：建议开一个创造模式会话，让它读 `node_modules/dsh-beta-battle-mode/cordis.patch.yml`，按你的 DSH 版本改一遍、写进你自己的 profile 层——这是 AI 时代的特点：适配成本已经不在上游了（狗头）。

## License

MIT
