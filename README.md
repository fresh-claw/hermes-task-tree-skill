# Hermes Task Tree Skill

让 Hermes / WorkBuddy / OpenClaw 在重启、压缩上下文、切换会话后，仍能找回目标、进度和下一步。

这个 Skill 用脑科学里的工作记忆、情景记忆、检索线索和执行控制，给 AI Agent 建立一套外部任务中枢。它解决的不是"多记一点内容"，而是让 Agent 保持任务结构：当前在做什么，已经完成什么，下一步该做什么，什么内容需要暂停。

## 它解决什么

- 长任务做到一半，Agent 换会话后不清楚当前目标。
- 上下文压缩后，关键进度和下一步消失。
- 用户说"记录下来"，Agent 误以为要马上执行。
- 多个项目在 Hermes、WorkBuddy、OpenClaw 之间切换，任务结构散在聊天里。
- 复杂工作没有层级，Agent 容易把大目标、子任务和动作混在一起。

## 脑科学解读

人的大脑不是靠把所有信息塞进短期记忆来完成复杂任务，而是靠几套机制配合：

- 工作记忆：前额叶维持当前目标和行动焦点。
- 情景记忆：海马体索引过去发生的事件和上下文。
- 检索线索：少量线索触发完整记忆回收。
- 执行控制：大脑区分"先记下"和"现在行动"。

这个 Skill 把这些机制翻译成 Agent 可执行的结构：

| 大脑机制 | Agent 设计 | 作用 |
| --- | --- | --- |
| 工作记忆 | memory 压缩摘要 | 每轮对话快速看到当前任务 |
| 情景记忆 | persistent_config.json | 保存完整任务树和状态 |
| 检索线索 | session_search | 从历史对话找回断点 |
| 执行控制 | SOUL.md 规则 | 区分记录、规划和执行 |

结果是：Agent 不再依赖单次聊天上下文，而是通过任务树维持长期目标。

## 核心设计

三层任务连续性：

1. memory：保存 800 字以内的压缩任务摘要，作为每轮对话入口。
2. persistent_config.json：保存完整任务树，作为权威任务结构。
3. session_search：在需要恢复时检索历史对话，作为最后防线。

三条行为纪律：

1. 复杂任务结束阶段后，保存进度、阻塞项和下一步。
2. 每次收到用户消息，先判断当前任务节点。
3. 区分"记录"和"执行"，不把整理任务误当成开始工作。

## 适合谁

- Hermes 用户：长任务、代码修复、内容生产、跨会话继续。
- WorkBuddy 用户：多事项并行、团队事项整理、重复任务推进。
- OpenClaw 用户：多 Agent 协作、技能库维护、自动化工作流。
- 任何本地 Agent 用户：需要任务恢复、状态同步和清晰下一步。

## 快速安装

### 1. 添加 SOUL.md 规则

把下面几条加入 `~/.hermes/SOUL.md` 或对应 profile 的 `SOUL.md`：

```markdown
## 任务状态必须持久化
- 复杂任务结束阶段后，用 memory 保存进度。
- 格式：ACTIVE TASK: <描述> | STATUS: <状态> | PROGRESS: <进度> | BLOCKERS: <阻塞项> | NEXT: <下一步>
- 会话开始时，先检查 memory 中是否有未完成的 ACTIVE TASK。

## 任务树导航
- 每次收到用户消息，先判断当前处于任务树的哪个节点。
- 任务树结构：大任务 -> 子任务 -> 具体行动。
- 任务树存储于 persistent_config.json，跨会话保持。
- 遇到歧义先反问。
- 回复开头声明当前节点位置，例如：1.2 前端开发 > 1.2.3 修复登录页样式。

## 记录不等于执行
- "列出来 / 记下来 / 加入任务树" = 更新任务树，不执行。
- "开始 / 继续 / 做" = 执行。
- 不确定时先反问。

## persistent_config.json 必须合并写入
- persistent_config.json 是任务树的权威存储，禁止直接覆盖。
- 任何修改必须先读取完整 JSON，再合并新增或修改内容，再写回。
- 严禁不读取原文件就直接写入。
```

### 2. 创建任务树配置

路径：

```text
~/.hermes/config/persistent_config.json
```

参考模板见：

```text
examples/persistent_config.example.json
```

### 3. 安装 Skill

创建目录：

```text
~/.hermes/skills/productivity/task-tree/
```

把本仓库的 `SKILL.md` 放到该目录。

### 4. 注入 memory 摘要

参考：

```text
examples/memory-template.txt
```

把压缩任务摘要加入 Hermes memory。摘要用于快速定位，完整任务结构仍以 `persistent_config.json` 为准。

## 使用方式

你可以直接对 Agent 说：

```text
列出任务树
把"整理官网文案"加入任务树
继续做 1.2
把 1.2.3 标为 completed
恢复任务树
```

Agent 应该做到：

- 展示完整任务树，不省略子任务。
- 新增任务时更新配置和 memory 摘要。
- 切换任务时从历史断点继续。
- 用户要求记录时，不主动开始执行。

## 验证

检查 JSON 格式：

```bash
python3 -m json.tool ~/.hermes/config/persistent_config.json > /dev/null && echo OK || echo INVALID
```

重启 Hermes 后输入：

```text
列出任务树
```

预期结果：Agent 能展示完整任务树、当前状态和下一步。

## 仓库结构

```text
.
├── README.md
├── SKILL.md
├── examples
│   ├── memory-template.txt
│   └── persistent_config.example.json
└── LICENSE
```

## 一句话

这个 Skill 给 AI Agent 加了一套外部工作记忆：用任务树保存目标，用 memory 提供线索，用历史检索找回断点，用执行规则防止误动作。
